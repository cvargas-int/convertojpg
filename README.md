<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Image Converter (HEIC to JPG) & Compressor</title>
    <!-- Load Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Load Inter Font -->
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap');
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f7f9fb;
        }
        /* Custom styles for the file input appearance */
        #file-input-label {
            transition: all 0.2s ease-in-out;
        }
        #file-input-label:hover {
            box-shadow: 0 4px 15px rgba(59, 130, 246, 0.4);
        }
    </style>
    <!-- Load heic2any for HEIC support -->
    <script src="https://cdn.jsdelivr.net/npm/heic2any@0.0.4/dist/heic2any.min.js"></script>
</head>
<body class="min-h-screen flex items-center justify-center p-4">

    <div class="w-full max-w-xl bg-white shadow-2xl rounded-xl p-8 space-y-6">
        <h1 class="text-3xl font-bold text-gray-800 text-center">
            Image Converter & Compressor
        </h1>
        <p class="text-center text-sm text-gray-500">
            Convert any image (including HEIC) to compressed JPG format.
        </p>

        <!-- File Input Area -->
        <div class="space-y-4">
            <input type="file" id="imageFile" accept="image/*, .heic, .heif" class="hidden" onchange="handleFileChange(event)">
            <label for="imageFile" id="file-input-label" class="flex flex-col items-center justify-center p-6 border-4 border-dashed border-blue-300 rounded-lg cursor-pointer bg-blue-50 hover:bg-blue-100 text-blue-600">
                <svg class="w-8 h-8" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 16a4 4 0 01-.88-7.903A5 5 0 1115.9 6L16 6a5 5 0 014 4.973V19a2 2 0 01-2 2h-3.5m-7.85-8.65A2 2 0 0013 13.5v-1m-4.5 4.5h3"></path></svg>
                <span class="mt-2 text-base font-semibold">Click to select file</span>
                <span id="file-name" class="text-xs text-gray-500 mt-1">PNG, JPG, HEIC, or other image formats supported.</span>
            </label>
        </div>

        <!-- Quality Slider and Controls -->
        <div id="controls-section" class="hidden space-y-4 bg-gray-50 p-4 rounded-lg">
            <label for="quality" class="block text-sm font-medium text-gray-700">Compression Quality (JPG Output)</label>
            <div class="flex items-center space-x-4">
                <input type="range" id="quality" min="10" max="100" value="80" step="1" oninput="updateQualityValue(event)" class="w-full h-2 bg-blue-100 rounded-lg appearance-none cursor-pointer range-lg">
                <span id="quality-value" class="w-12 text-center font-mono text-sm p-1 bg-white border rounded-md">80%</span>
            </div>
            <p class="text-xs text-gray-500">Lower quality results in a smaller file size.</p>
        </div>

        <!-- Status and Results -->
        <div class="space-y-3">
            <div id="status-message" class="text-center text-sm text-red-500 font-medium"></div>

            <div id="results-panel" class="hidden p-4 bg-green-50 border border-green-200 rounded-lg">
                <div class="grid grid-cols-2 gap-2 text-sm text-gray-700">
                    <p class="font-semibold">Original Size:</p>
                    <p id="original-size">--</p>
                    <p class="font-semibold">Output Format:</p>
                    <p>JPG</p>
                    <p class="font-semibold">Compressed Size:</p>
                    <p id="compressed-size" class="font-bold text-green-700">--</p>
                    <p class="font-semibold">Reduction:</p>
                    <p id="reduction-amount">--</p>
                </div>
            </div>
        </div>

        <!-- Action Button -->
        <button id="download-button" onclick="processImageAndDownload()" disabled class="w-full flex items-center justify-center px-6 py-3 border border-transparent text-base font-medium rounded-md text-white bg-blue-600 hover:bg-blue-700 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-blue-500 disabled:opacity-50 transition-colors">
            <svg id="download-icon" class="w-5 h-5 mr-2" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-4l-4 4m0 0l-4-4m4 4V4"></path></svg>
            <span id="button-text">Select Image to Begin</span>
        </button>
    </div>

    <!-- Hidden Canvas for Image Processing -->
    <canvas id="image-canvas" class="hidden"></canvas>

    <script>
        // Global variables to hold the original image and data
        let originalImageBlob = null;
        let originalFileName = "";
        let canvas = document.getElementById('image-canvas');
        let ctx = canvas.getContext('2d');

        // --- Utility Functions ---

        /**
         * Converts a byte size to a human-readable string.
         * @param {number} bytes 
         * @returns {string}
         */
        function formatBytes(bytes) {
            if (bytes === 0) return '0 Bytes';
            const k = 1024;
            const sizes = ['Bytes', 'KB', 'MB', 'GB', 'TB'];
            const i = Math.floor(Math.log(bytes) / Math.log(k));
            return parseFloat((bytes / Math.pow(k, i)).toFixed(2)) + ' ' + sizes[i];
        }

        /**
         * Resets the UI state.
         */
        function resetUI() {
            document.getElementById('file-name').textContent = 'PNG, JPG, HEIC, or other image formats supported.';
            document.getElementById('status-message').textContent = '';
            document.getElementById('controls-section').classList.add('hidden');
            document.getElementById('results-panel').classList.add('hidden');
            document.getElementById('download-button').disabled = true;
            document.getElementById('button-text').textContent = 'Select Image to Begin';
        }

        /**
         * Converts an image Blob (potentially HEIC) into an Image object.
         * @param {Blob} blob - The file blob.
         * @returns {Promise<HTMLImageElement>}
         */
        async function convertBlobToImage(blob) {
            return new Promise((resolve, reject) => {
                const img = new Image();
                img.onload = () => resolve(img);
                img.onerror = (e) => reject('Failed to load image from Blob.');
                img.src = URL.createObjectURL(blob);
            });
        }
        
        // --- Event Handlers ---

        /**
         * Handles the file selection change event.
         * Converts HEIC/HEIF files to a standard image format (PNG) before processing.
         * @param {Event} event 
         */
        async function handleFileChange(event) {
            resetUI();

            const file = event.target.files[0];
            if (!file) {
                return;
            }

            originalFileName = file.name;
            const fileNameDisplay = document.getElementById('file-name');
            const statusMessage = document.getElementById('status-message');
            const controlsSection = document.getElementById('controls-section');
            const downloadButton = document.getElementById('download-button');
            const buttonText = document.getElementById('button-text');

            fileNameDisplay.textContent = `Selected: ${originalFileName}`;
            downloadButton.disabled = true;
            buttonText.textContent = 'Processing File...';
            statusMessage.textContent = 'Processing...';

            // Check if the file is HEIC or HEIF
            if (file.type === 'image/heic' || file.type === 'image/heif' || originalFileName.toLowerCase().endsWith('.heic') || originalFileName.toLowerCase().endsWith('.heif')) {
                statusMessage.textContent = 'HEIC/HEIF detected. Converting to standard image format...';
                try {
                    // Use heic2any to convert HEIC to PNG Blob
                    const conversionBlob = await heic2any({
                        blob: file,
                        toType: "image/png",
                        quality: 1
                    });

                    // Update the global blob and original size
                    originalImageBlob = conversionBlob;

                    // Draw the image on the canvas immediately to prepare for compression
                    const imageElement = await convertBlobToImage(conversionBlob);
                    
                    canvas.width = imageElement.width;
                    canvas.height = imageElement.height;
                    ctx.drawImage(imageElement, 0, 0);
                    
                    document.getElementById('original-size').textContent = formatBytes(conversionBlob.size);
                    statusMessage.textContent = `HEIC successfully converted to PNG in memory. Ready for JPG compression.`;
                    
                } catch (error) {
                    console.error('HEIC Conversion Error:', error);
                    statusMessage.textContent = 'Error: Could not convert HEIC/HEIF file.';
                    originalImageBlob = null;
                    downloadButton.disabled = true;
                    buttonText.textContent = 'Select Image to Begin';
                    return;
                }
            } else {
                // For non-HEIC files, just store the blob and draw
                originalImageBlob = file;
                document.getElementById('original-size').textContent = formatBytes(file.size);

                try {
                    const imageElement = await convertBlobToImage(file);
                    
                    canvas.width = imageElement.width;
                    canvas.height = imageElement.height;
                    ctx.drawImage(imageElement, 0, 0);

                    statusMessage.textContent = `Image loaded. Ready for JPG compression.`;
                } catch (error) {
                    console.error('Image Load Error:', error);
                    statusMessage.textContent = 'Error: Could not load the selected image file.';
                    originalImageBlob = null;
                    downloadButton.disabled = true;
                    buttonText.textContent = 'Select Image to Begin';
                    return;
                }
            }
            
            // Once ready, show controls and run an initial compression process
            controlsSection.classList.remove('hidden');
            processImageForPreview();
        }

        /**
         * Updates the quality value display and processes the image for preview/status.
         * @param {Event} event 
         */
        function updateQualityValue(event) {
            const qualityValue = event.target.value;
            document.getElementById('quality-value').textContent = `${qualityValue}%`;
            processImageForPreview();
        }


        /**
         * Processes the image using the current quality setting and updates the size stats.
         * This function does NOT trigger download.
         */
        function processImageForPreview() {
            if (!originalImageBlob) return;
            
            const qualityInput = document.getElementById('quality');
            // Quality is from 0.0 to 1.0
            const quality = parseFloat(qualityInput.value) / 100;
            
            // Use canvas to export as JPG with the specified quality
            const dataURL = canvas.toDataURL('image/jpeg', quality);
            
            // Convert DataURL length to Blob size (rough estimate: size is about 75% of dataURL length for base64)
            const base64 = dataURL.split(',')[1];
            const compressedSize = Math.floor(base64.length * 0.75); // Estimate bytes from base64 length
            
            const originalSize = originalImageBlob.size;
            const reduction = originalSize > 0 ? (1 - (compressedSize / originalSize)) * 100 : 0;

            // Update UI elements
            document.getElementById('compressed-size').textContent = formatBytes(compressedSize);
            document.getElementById('reduction-amount').textContent = `${reduction.toFixed(1)}%`;
            document.getElementById('results-panel').classList.remove('hidden');

            const downloadButton = document.getElementById('download-button');
            downloadButton.disabled = false;
            document.getElementById('button-text').textContent = 'Download Compressed JPG';
        }

        /**
         * Executes the final compression and triggers the download.
         */
        function processImageAndDownload() {
            if (!originalImageBlob) {
                document.getElementById('status-message').textContent = 'Please select a file first.';
                return;
            }

            const qualityInput = document.getElementById('quality');
            const quality = parseFloat(qualityInput.value) / 100;
            const buttonText = document.getElementById('button-text');
            
            buttonText.textContent = 'Compressing...';
            
            // This is the actual compressed Data URL
            const dataURL = canvas.toDataURL('image/jpeg', quality);

            // Convert DataURL to a Blob
            const parts = dataURL.split(';base64,');
            const contentType = parts[0].split(':')[1];
            const raw = window.atob(parts[1]);
            const rawLength = raw.length;
            const uInt8Array = new Uint8Array(rawLength);
            
            for (let i = 0; i < rawLength; ++i) {
                uInt8Array[i] = raw.charCodeAt(i);
            }
            const compressedBlob = new Blob([uInt8Array], { type: contentType });

            // Create a temporary link element and trigger download
            const link = document.createElement('a');
            let newFileName = originalFileName.substring(0, originalFileName.lastIndexOf('.')) || originalFileName;
            newFileName = newFileName.replace(/\s/g, '_'); // Replace spaces with underscores
            
            link.download = `${newFileName}_compressed_${Math.round(quality * 100)}.jpg`;
            link.href = URL.createObjectURL(compressedBlob);
            
            document.body.appendChild(link);
            link.click();
            document.body.removeChild(link);
            
            // Restore button state
            buttonText.textContent = 'Download Complete!';
            setTimeout(() => {
                buttonText.textContent = 'Download Compressed JPG';
            }, 1500);
        }

    </script>
</body>
</html>
