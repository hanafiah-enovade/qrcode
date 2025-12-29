<template>
  <div class="container">
    <div class="card">
      <h1 class="title">QR Code Generator</h1>
      <p class="subtitle">Enter text or URL to generate a QR code</p>
      
      <div class="input-group">
        <textarea
          v-model="inputText"
          placeholder="Enter text, URL, or any data..."
          class="input"
          rows="4"
        />
      </div>

      <div class="options">
        <div class="option-group">
          <label for="size">Size:</label>
          <input
            id="size"
            v-model.number="size"
            type="range"
            min="200"
            max="600"
            step="50"
            class="slider"
          />
          <span class="size-value">{{ size }}px</span>
        </div>

        <div class="option-group">
          <label for="errorLevel">Error Correction:</label>
          <select id="errorLevel" v-model="errorCorrectionLevel" class="select">
            <option value="L">L - Low (~7%)</option>
            <option value="M">M - Medium (~15%)</option>
            <option value="Q">Q - Quartile (~25%)</option>
            <option value="H">H - High (~30%)</option>
          </select>
        </div>
      </div>

      <button @click="generateQR" class="button" :disabled="!inputText.trim()">
        Generate QR Code
      </button>

      <div v-if="qrCodeDataUrl" class="qr-container">
        <div class="qr-wrapper">
          <img :src="qrCodeDataUrl" :alt="'QR Code for ' + inputText" class="qr-image" />
        </div>
        <div class="actions">
          <button @click="downloadQR" class="button button-secondary">
            Download QR Code
          </button>
          <button @click="copyToClipboard" class="button button-secondary">
            Copy Image
          </button>
        </div>
      </div>

      <div v-if="error" class="error">
        {{ error }}
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
const inputText = ref('')
const qrCodeDataUrl = ref('')
const size = ref(300)
const errorCorrectionLevel = ref<'L' | 'M' | 'Q' | 'H'>('M')
const error = ref('')

const generateQR = async () => {
  if (!inputText.value.trim()) {
    error.value = 'Please enter some text to generate a QR code'
    return
  }

  if (import.meta.server) return

  try {
    error.value = ''
    const QRCode = (await import('qrcode')).default
    const dataUrl = await QRCode.toDataURL(inputText.value, {
      width: size.value,
      margin: 2,
      errorCorrectionLevel: errorCorrectionLevel.value,
      color: {
        dark: '#000000',
        light: '#FFFFFF'
      }
    })
    qrCodeDataUrl.value = dataUrl
  } catch (err) {
    error.value = 'Failed to generate QR code: ' + (err instanceof Error ? err.message : 'Unknown error')
    qrCodeDataUrl.value = ''
  }
}

const downloadQR = () => {
  if (!qrCodeDataUrl.value) return

  const link = document.createElement('a')
  link.download = `qrcode-${Date.now()}.png`
  link.href = qrCodeDataUrl.value
  link.click()
}

const copyToClipboard = async () => {
  if (!qrCodeDataUrl.value) return

  try {
    const response = await fetch(qrCodeDataUrl.value)
    const blob = await response.blob()
    await navigator.clipboard.write([
      new ClipboardItem({ 'image/png': blob })
    ])
    alert('QR code copied to clipboard!')
  } catch (err) {
    error.value = 'Failed to copy to clipboard: ' + (err instanceof Error ? err.message : 'Unknown error')
  }
}

// Auto-generate when input changes (debounced)
let debounceTimer: NodeJS.Timeout | null = null
watch(inputText, () => {
  if (debounceTimer) clearTimeout(debounceTimer)
  debounceTimer = setTimeout(() => {
    if (inputText.value.trim()) {
      generateQR()
    } else {
      qrCodeDataUrl.value = ''
    }
  }, 500)
})

watch([size, errorCorrectionLevel], () => {
  if (inputText.value.trim()) {
    generateQR()
  }
})
</script>

<style scoped>
.container {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 2rem;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
}

.card {
  background: white;
  border-radius: 20px;
  padding: 2.5rem;
  max-width: 600px;
  width: 100%;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
}

.title {
  font-size: 2.5rem;
  font-weight: 700;
  margin: 0 0 0.5rem 0;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  text-align: center;
}

.subtitle {
  text-align: center;
  color: #666;
  margin: 0 0 2rem 0;
  font-size: 1rem;
}

.input-group {
  margin-bottom: 1.5rem;
}

.input {
  width: 100%;
  padding: 1rem;
  border: 2px solid #e0e0e0;
  border-radius: 10px;
  font-size: 1rem;
  font-family: inherit;
  resize: vertical;
  transition: border-color 0.3s;
  box-sizing: border-box;
}

.input:focus {
  outline: none;
  border-color: #667eea;
}

.options {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
  margin-bottom: 1.5rem;
}

.option-group {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.option-group label {
  font-weight: 500;
  color: #333;
  min-width: 120px;
}

.slider {
  flex: 1;
  height: 6px;
  border-radius: 3px;
  background: #e0e0e0;
  outline: none;
  -webkit-appearance: none;
}

.slider::-webkit-slider-thumb {
  -webkit-appearance: none;
  appearance: none;
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: #667eea;
  cursor: pointer;
}

.slider::-moz-range-thumb {
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: #667eea;
  cursor: pointer;
  border: none;
}

.size-value {
  min-width: 60px;
  text-align: right;
  font-weight: 500;
  color: #667eea;
}

.select {
  flex: 1;
  padding: 0.75rem;
  border: 2px solid #e0e0e0;
  border-radius: 10px;
  font-size: 1rem;
  font-family: inherit;
  background: white;
  cursor: pointer;
  transition: border-color 0.3s;
}

.select:focus {
  outline: none;
  border-color: #667eea;
}

.button {
  width: 100%;
  padding: 1rem;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border: none;
  border-radius: 10px;
  font-size: 1.1rem;
  font-weight: 600;
  cursor: pointer;
  transition: transform 0.2s, box-shadow 0.2s;
  margin-bottom: 1.5rem;
}

.button:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 10px 20px rgba(102, 126, 234, 0.4);
}

.button:active:not(:disabled) {
  transform: translateY(0);
}

.button:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.qr-container {
  margin-top: 2rem;
  text-align: center;
}

.qr-wrapper {
  background: white;
  padding: 1.5rem;
  border-radius: 15px;
  display: inline-block;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
  margin-bottom: 1.5rem;
}

.qr-image {
  display: block;
  max-width: 100%;
  height: auto;
}

.actions {
  display: flex;
  gap: 1rem;
  justify-content: center;
}

.button-secondary {
  flex: 1;
  max-width: 200px;
  background: #f5f5f5;
  color: #333;
  margin-bottom: 0;
}

.button-secondary:hover:not(:disabled) {
  background: #e0e0e0;
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.2);
}

.error {
  margin-top: 1rem;
  padding: 1rem;
  background: #fee;
  color: #c33;
  border-radius: 10px;
  text-align: center;
}

@media (max-width: 640px) {
  .card {
    padding: 1.5rem;
  }

  .title {
    font-size: 2rem;
  }

  .option-group {
    flex-direction: column;
    align-items: flex-start;
    gap: 0.5rem;
  }

  .option-group label {
    min-width: auto;
  }

  .size-value {
    align-self: flex-end;
  }

  .actions {
    flex-direction: column;
  }

  .button-secondary {
    max-width: 100%;
  }
}
</style>

