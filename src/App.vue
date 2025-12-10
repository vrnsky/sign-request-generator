<template>
  <div class="app">
    <header>
      <h1>Sign Request Generator</h1>
      <p>Upload files and verify digital signatures</p>
    </header>

    <main>
      <div class="input-section">
        <div class="panel">
          <label>Request JSON</label>
          <textarea
            v-model="requestJson"
            placeholder="Paste your request JSON here..."
            spellcheck="false"
          ></textarea>
        </div>

        <div class="panel">
          <label>Modified Request</label>
          <textarea
            v-model="modifiedRequestJson"
            readonly
            placeholder="Generated modified request will appear here..."
            spellcheck="false"
          ></textarea>
        </div>
      </div>

      <div class="file-upload-section">
        <label>Upload Files</label>
        <div
          class="dropzone"
          :class="{ 'dragover': isDragging }"
          @drop.prevent="handleDrop"
          @dragover.prevent="isDragging = true"
          @dragleave.prevent="isDragging = false"
        >
          <div class="dropzone-content">
            <svg xmlns="http://www.w3.org/2000/svg" width="48" height="48" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"></path>
              <polyline points="17 8 12 3 7 8"></polyline>
              <line x1="12" y1="3" x2="12" y2="15"></line>
            </svg>
            <p>Drag & drop files here or click to browse</p>
            <p class="hint">Upload binary files and their corresponding .sig files</p>
            <input
              type="file"
              ref="fileInput"
              multiple
              @change="handleFileSelect"
            >
          </div>
        </div>

        <div v-if="uploadedFiles.length > 0" class="files-list">
          <h3>Uploaded Files ({{ uploadedFiles.length }})</h3>
          <div class="file-item" v-for="(file, index) in uploadedFiles" :key="index">
            <span class="file-name">{{ file.name }}</span>
            <span class="file-size">{{ formatFileSize(file.size) }}</span>
            <button @click="removeFile(index)" class="remove-btn">×</button>
          </div>
        </div>
      </div>

      <div class="actions">
        <button @click="generateModifiedRequest" :disabled="!canGenerate" class="btn btn-primary">
          Generate
        </button>
        <button @click="verifySignatures" :disabled="!canVerify" class="btn btn-secondary">
          Check
        </button>
      </div>

      <div v-if="error" class="error-message">
        {{ error }}
      </div>

      <div v-if="verificationResults.length > 0" class="results-section">
        <h2>Verification Results</h2>
        <div
          v-for="(result, index) in verificationResults"
          :key="index"
          class="result-item"
          :class="{ 'success': result.valid, 'error': !result.valid }"
        >
          <h3>Document {{ index + 1 }}: {{ result.documentType }}</h3>
          <div class="result-details">
            <pre>{{ JSON.stringify(result.response, null, 2) }}</pre>
          </div>
        </div>
      </div>

      <div v-if="isVerifying" class="loading">
        <div class="spinner"></div>
        <p>Verifying signatures...</p>
      </div>
    </main>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const requestJson = ref('')
const modifiedRequestJson = ref('')
const uploadedFiles = ref([])
const isDragging = ref(false)
const fileInput = ref(null)
const verificationResults = ref([])
const isVerifying = ref(false)
const error = ref('')

const canGenerate = computed(() => {
  return requestJson.value.trim() !== '' && uploadedFiles.value.length > 0
})

const canVerify = computed(() => {
  return modifiedRequestJson.value.trim() !== ''
})

const formatFileSize = (bytes) => {
  if (bytes === 0) return '0 Bytes'
  const k = 1024
  const sizes = ['Bytes', 'KB', 'MB']
  const i = Math.floor(Math.log(bytes) / Math.log(k))
  return Math.round(bytes / Math.pow(k, i) * 100) / 100 + ' ' + sizes[i]
}

const handleDrop = (e) => {
  isDragging.value = false
  const files = Array.from(e.dataTransfer.files)
  uploadedFiles.value.push(...files)
}

const handleFileSelect = (e) => {
  const files = Array.from(e.target.files)
  uploadedFiles.value.push(...files)
}

const removeFile = (index) => {
  uploadedFiles.value.splice(index, 1)
}

const fileToBase64 = (file) => {
  return new Promise((resolve, reject) => {
    const reader = new FileReader()
    reader.onload = () => {
      const base64 = reader.result.split(',')[1]
      resolve(base64)
    }
    reader.onerror = reject
    reader.readAsDataURL(file)
  })
}

const matchFiles = () => {
  const fileGroups = {}

  // Group files by base name
  uploadedFiles.value.forEach(file => {
    const isSigFile = file.name.endsWith('.sig')
    const baseName = isSigFile ? file.name.replace('.sig', '') : file.name

    if (!fileGroups[baseName]) {
      fileGroups[baseName] = { binary: null, signature: null }
    }

    if (isSigFile) {
      fileGroups[baseName].signature = file
    } else {
      fileGroups[baseName].binary = file
    }
  })

  return fileGroups
}

const generateModifiedRequest = async () => {
  error.value = ''

  try {
    const request = JSON.parse(requestJson.value)

    if (!request.documents || !Array.isArray(request.documents)) {
      throw new Error('Invalid request: documents array not found')
    }

    const fileGroups = matchFiles()
    const modifiedDocuments = []

    // Process each document from the original request
    for (const doc of request.documents) {
      const docType = doc.type

      // Find matching file group
      let matchedGroup = null
      for (const [baseName, group] of Object.entries(fileGroups)) {
        if (group.binary && group.signature) {
          matchedGroup = group
          break
        }
      }

      if (matchedGroup) {
        const binaryBase64 = await fileToBase64(matchedGroup.binary)
        const signatureBase64 = await fileToBase64(matchedGroup.signature)

        modifiedDocuments.push({
          type: docType,
          files: [
            {
              detachedSignature: {
                type: 'CMS',
                signature: signatureBase64
              },
              value: binaryBase64
            }
          ]
        })

        // Remove used files from groups
        delete fileGroups[Object.keys(fileGroups).find(k => fileGroups[k] === matchedGroup)]
      }
    }

    const modifiedRequest = { documents: modifiedDocuments }
    modifiedRequestJson.value = JSON.stringify(modifiedRequest, null, 2)

  } catch (err) {
    error.value = `Error generating modified request: ${err.message}`
  }
}

const verifySignatures = async () => {
  error.value = ''
  verificationResults.value = []
  isVerifying.value = true

  try {
    const modifiedRequest = JSON.parse(modifiedRequestJson.value)

    if (!modifiedRequest.documents || !Array.isArray(modifiedRequest.documents)) {
      throw new Error('Invalid modified request: documents array not found')
    }

    // Verify each document's files
    for (const doc of modifiedRequest.documents) {
      if (!doc.files || !Array.isArray(doc.files)) {
        continue
      }

      for (const file of doc.files) {
        try {
          const verificationRequest = {
            Source: file.value,
            Content: file.detachedSignature.signature,
            SignatureType: 'CMS'
          }

          const response = await fetch('https://dss.cryptopro.ru/verify/rest/api/signatures', {
            method: 'POST',
            headers: {
              'Content-Type': 'application/json'
            },
            body: JSON.stringify(verificationRequest)
          })

          const result = await response.json()

          verificationResults.value.push({
            documentType: doc.type,
            valid: response.ok,
            response: result
          })
        } catch (err) {
          verificationResults.value.push({
            documentType: doc.type,
            valid: false,
            response: { error: err.message }
          })
        }
      }
    }
  } catch (err) {
    error.value = `Error verifying signatures: ${err.message}`
  } finally {
    isVerifying.value = false
  }
}
</script>
