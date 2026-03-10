<script setup>
import 'superdoc/style.css';
import { onMounted, onBeforeUnmount, shallowRef, ref } from 'vue';
import { useRoute } from 'vue-router';
import { SuperDoc } from 'superdoc';

// Default documents
import defaultDocument from '/default.docx?url';
import UploadFile from './UploadFile.vue';

import * as pdfjsLib from 'pdfjs-dist/build/pdf.mjs';
import * as pdfjsViewer from 'pdfjs-dist/web/pdf_viewer.mjs';

const pathToWorker = new URL('pdfjs-dist/build/pdf.worker.min.mjs', import.meta.url).toString();

// Define DOCX mime type locally to avoid missing dependency
const DOCX = 'application/vnd.openxmlformats-officedocument.wordprocessingml.document';

const route = useRoute();
const superdoc = shallowRef(null);
const connectedUsers = ref([]);
const hoveredUser = ref(null);
const currentUser = ref(null);
const showToolbar = ref(true);
const viewMode = ref('docx'); // 'docx' or 'pdf'
const currentDocument = ref(null); // Stores the current document blob/file
const defaultDocxBlob = ref(null); // Stores the default.docx blob
const isConverting = ref(false);

const handleImport = async (file) => {
  const isPdf = file.type === 'application/pdf' || file.name?.endsWith('.pdf');

  if (isPdf) {
    // PDF — переключаем режим и рендерим напрямую, без replaceFile
    currentDocument.value = file;
    viewMode.value = 'pdf';

    if (superdoc.value) {
      superdoc.value.destroy();
      superdoc.value = null;
      document.querySelector('#superdoc').innerHTML = '';
    }

    await init(file);
    return;
  }

  // DOCX — стандартный путь
  if (!superdoc.value?.activeEditor) return;
  try {
    currentDocument.value = file;
    await superdoc.value.activeEditor.replaceFile(file);
    console.log('Document imported successfully');
  } catch (error) {
    console.error('Failed to import document:', error);
  }
};

const toggleViewMode = async () => {
  const newMode = viewMode.value === 'docx' ? 'pdf' : 'docx';
  viewMode.value = newMode;

  // Уничтожаем старый инстанс и чистим контейнер
  if (superdoc.value) {
    superdoc.value.destroy();
    superdoc.value = null;
    document.querySelector('#superdoc').innerHTML = '';
  }

  if (newMode === 'pdf') {
    // Получаем docx blob для конвертации
    const docxBlob = currentDocument.value || defaultDocxBlob.value;
    
    try {
      isConverting.value = true;
      const formData = new FormData();
      formData.append('file', docxBlob, 'document.docx');
      const response = await fetch('/api/convert', { method: 'POST', body: formData });
      if (!response.ok) throw new Error(`HTTP ${response.status}`);
      const arrayBuffer = await response.arrayBuffer();
      const pdfBlob = new Blob([arrayBuffer], { type: 'application/pdf' });
      await init(pdfBlob);
    } catch (e) {
      console.error('Conversion failed:', e);
      viewMode.value = 'docx'; // откат при ошибке
    } finally {
      isConverting.value = false;
    }
  } else {
    await init(currentDocument.value || null);
  }
};

const exportDocx = async () => {
  const editor = superdoc.value?.activeEditor;
  if (!editor) return;

  const result = await editor.exportDocx();
  const blob = new Blob([result], { type: DOCX });
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url;
  a.download = 'exported.docx';
  a.click();
};

const generateUserInfo = async () => {
  const response = await fetch('/user');
  return await response.json();
};

const handleImageUpload = (file) => {
  return new Promise((resolve, reject) => {
    let reader = new FileReader();
    reader.onload = (event) => {
      const dataUrl = event.target.result;
      const mediaPath = `word/media/${file.name}`;

      if (superdoc.value?.ydoc) {
        const mediaMap = superdoc.value.ydoc.getMap('media');
        mediaMap.set(mediaPath, dataUrl);
      }

      resolve(dataUrl);
    };
    reader.onerror = reject;
    setTimeout(() => reader.readAsDataURL(file), 250);
  });
};

const setupMediaObserver = (ydoc, editor) => {
  const mediaMap = ydoc.getMap('media');
  const imageStorage = editor?.storage?.image;
  // Set up observer for real-time media sync
  mediaMap.observe((ymapEvent) => {
    ymapEvent.changes.keys.forEach((change, key) => {
      if (change.action !== 'add') return;
      const mediaUrl = mediaMap.get(key);

      // Sync to local editor storage
      if (imageStorage && mediaUrl) {
        imageStorage.media[key] = mediaUrl;
        const { state, view } = editor;
        if (view && state) {
          // Create an empty transaction to trigger re-render
          const tr = state.tr;
          view.dispatch(tr);
        }
      }
    });
  });
  // Initial sync of existing media
  mediaMap.forEach((mediaUrl, mediaPath) => {
    if (imageStorage && mediaUrl) {
      imageStorage.media[mediaPath] = mediaUrl;
    }
  });
};

const onAwarenessUpdate = (users) => {
  // Handle removed users
  if (users.removed && users.removed.length > 0) {
    users.removed.forEach(clientId => {
      const index = connectedUsers.value.findIndex(user => user.clientId === clientId);
      if (index !== -1) {
        console.log("Removing user:", connectedUsers.value[index]);
        connectedUsers.value.splice(index, 1);
      }
    });
  }

  // Handle added users
  if (users.added && users.added.length > 0) {
    users.added.forEach(clientId => {
      const userState = users.states.find(user => user.clientId === clientId);
      if (userState && userState.name && !connectedUsers.value.find(u => u.clientId === clientId)) {
        console.log("Adding user:", userState);
        connectedUsers.value.push(userState);
      }
    });
  }

  // Fallback: if no added/removed, update wholesale (initial load)
  if ((!users.added || users.added.length === 0) && (!users.removed || users.removed.length === 0)) {
    if (users.states) {
      connectedUsers.value = users.states.filter(user => user && user.name);
    }
  }
};

const init = async (docToLoad = null) => {
  const documentId = route.params.documentId;
  const wsUrl = import.meta.env.VITE_WS_URL || 'ws://localhost:3050';
  const user = await generateUserInfo();
  currentUser.value = user;

  // Check if hide-toolbar query param is present
  const hideToolbar = route.query['hide-toolbar'] === 'true';
  showToolbar.value = !hideToolbar;

  let fileBlob = null;

  // Determine which document to load
  if (docToLoad) {
    fileBlob = docToLoad;
  } else if (currentDocument.value) {
    fileBlob = currentDocument.value;
  } else {
    // Load default.docx for viewing
    try {
      const response = await fetch(defaultDocument);
      const blob = await response.blob();
      fileBlob = blob;
      defaultDocxBlob.value = blob;
    } catch (e) {
      console.error('Failed to load default document:', e);
      return;
    }
  }

  // Store the default docx blob if not already stored
  if (!defaultDocxBlob.value) {
    try {
      const response = await fetch(defaultDocument);
      const blob = await response.blob();
      defaultDocxBlob.value = blob;
    } catch (e) {
      console.error('Failed to cache default document:', e);
    }
  }

  const config = {
    selector: '#superdoc',
    document: fileBlob,
    documentMode: viewMode.value === 'pdf' ? 'viewing' : 'editing',
    pagination: true,
    rulers: true,
    colors: ['#a11134', '#2a7e34', '#b29d11', '#2f4597', '#ab5b22'],
    user,
    modules: {
      collaboration: {
        url: `${wsUrl}/doc`,
        token: 'token',
      },
      ...(viewMode.value === 'pdf' && {
      pdf: {
        pdfLib: pdfjsLib,
        pdfViewer: pdfjsViewer,
        setWorker: true,
        workerSrc: pathToWorker,
        textLayer: true,
        outputScale: 2,
      },
    }),
    },
    onPdfDocumentReady: () => {
      console.log('PDF ready');
    },
    handleImageUpload,
    onAwarenessUpdate,
    onReady: (event) => {
      console.log('SuperDoc is ready', event);
      const editor = event.superdoc.activeEditor;
      console.log('Active editor:', editor);

      // Set up media observer for collaboration
      const ydoc = event.superdoc.ydoc;
      if (ydoc && editor) {
        setupMediaObserver(ydoc, editor);
      }
    },
    onEditorCreate: async (event) => {
      const { editor } = event;

      if (!editor?.state) return;
      const textContent = editor.state.doc.textContent;

      const isEmpty = !textContent || textContent.trim().length === 0;
      if (!isEmpty) return;

      try {
        const response = await fetch(defaultDocument);
        const blob = await response.blob();
        const file = new File([blob], 'default.docx', { type: 'application/vnd.openxmlformats-officedocument.wordprocessingml.document' });

        await editor.replaceFile(file);
      } catch (error) {
        console.error('Error loading default content:', error);
      }
    },
    onContentError: ({ error, documentId, file }) => {
      console.error('Content loading error:', error);
      console.log('Failed document:', documentId, file);
    }
  };

  if (!hideToolbar) {
    config.toolbar = '#superdoc-toolbar';
    config.rulerContainer = '#superdoc-ruler';
  }

  // Destroy existing instance before creating new one
  if (superdoc.value) {
    superdoc.value.destroy();
  }

  superdoc.value = new SuperDoc(config);
};

onMounted(() => init());

onBeforeUnmount(() => {
  if (superdoc.value) {
    superdoc.value.destroy();
  }
});
</script>

<template>
  <div class="example-container">
    <div class="user-presence">
      <div class="current-user" v-if="currentUser">
        Connected as: {{ currentUser.name }}
      </div>
      <div class="document-controls">
         <UploadFile :update-file="handleImport" />
         <button class="control-btn" @click="exportDocx">Export DOCX</button>
         <!-- <button class="control-btn" @click="toggleViewMode" :disabled="isConverting">
           {{ isConverting ? 'Конвертация...' : viewMode === 'docx' ? 'View as PDF' : 'View as DOCX' }}
         </button> -->
      </div>
      <div class="user-avatars">
        <div
          v-for="user in connectedUsers"
          :key="user.name"
          class="user-avatar"
          :style="{ backgroundColor: user.color }"
          @mouseover="() => { console.log('Hovering:', user.name); hoveredUser = user.name; }"
          @mouseleave="() => { console.log('Left hover'); hoveredUser = null; }"
        >
          {{ user.name.split(' ').map(part => part.charAt(0)).join('').toUpperCase() }}
          <div
            v-if="hoveredUser === user.name"
            class="user-tooltip"
          >
            {{ user.name }}
          </div>
        </div>
      </div>
    </div>
    <div v-if="showToolbar" class="superdoc-toolbar">
      <div id="superdoc-toolbar"></div>
      <div id="superdoc-ruler"></div>
    </div>
    <div id="superdoc"></div>
  </div>
</template>

<style>
.superdoc-toolbar{
  width: 100%;
  background-color: #ffffff;
  position: sticky;
  top: 0;
  z-index: 100;
}
.user-presence {
  width: 100%;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 8px 16px;
  background: #ffffff;
}

.current-user {
  font-size: 14px;
  color: #666;
  font-weight: 500;
}

.user-avatars {
  display: flex;
  gap: 6px;
  flex-direction: row-reverse;
}

.user-avatar {
  position: relative;
  width: 28px;
  height: 28px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  color: white;
  font-weight: 600;
  font-size: 12px;
  cursor: pointer;
  border: 2px solid white;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.15);
}

.user-tooltip {
  position: absolute;
  top: 40px;
  left: 50%;
  transform: translateX(-50%);
  background: #333;
  color: white;
  padding: 6px 10px;
  border-radius: 6px;
  font-size: 12px;
  white-space: nowrap;
  z-index: 1000;
  font-weight: normal;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.2);
}

.user-tooltip::after {
  content: '';
  position: absolute;
  bottom: 100%;
  left: 50%;
  margin-left: -5px;
  border-width: 5px;
  border-style: solid;
  border-color: transparent transparent #333 transparent;
}

.document-controls {
  display: flex;
  gap: 10px;
  margin: 10px 16px;
}

.control-btn {
  background: #1355FF;
  color: white;
  border: none;
  padding: 10px 16px;
  border-radius: 6px;
  cursor: pointer;
  font-size: 14px;
  font-weight: 500;
  transition: background-color 0.2s;
}

.control-btn:hover {
  background: #0a3dff;
}

.control-btn:active {
  transform: translateY(1px);
}

.my-custom-toolbar {
  min-height: 60px;
  border: 1px solid #e5e5e5;
  border-radius: 8px 8px 0 0;
  background: #ffffff;
}
.ruler {
  display: flex;
  justify-content: center;
  background: #f5f5f5;
  border-top: 1px solid #e0e0e0;
  padding: 0;
  min-height: 25px;
}
.pagination-separator {
  background-color: gray;
}
.editor-container {
  border: 1px solid #ccc;
  border-radius: 0 0 8px 8px;
  border-top: none;
}
.fields > div {
  margin-bottom: 10px;
}
textarea {
  margin-left: 10px;
}
.my-custom-node-default-class {
  background-color: #1355FF;
  border-radius: 8px;
  cursor: pointer;
  color: white;
  display: inline-block;
  padding: 2px 8px;
  font-size: 12px;
}
.my-custom-node-default-class:hover {
  background-color: #0a3dff;
}
.draggable-field {
  background-color: #1355FF;
  border-radius: 8px;
  cursor: pointer;
  color: white;
  display: inline-block;
  padding: 2px 8px;
  font-size: 12px;
}
</style>
