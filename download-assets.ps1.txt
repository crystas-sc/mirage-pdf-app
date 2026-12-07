$ErrorActionPreference = 'Stop'
$Root = Split-Path -Parent $MyInvocation.MyCommand.Path
$Assets = Join-Path $Root 'assets'
$ModelDir = Join-Path $Assets 'models'
$CactusDir = Join-Path $Assets 'vendor/cactus'
$PdfDir = Join-Path $Assets 'vendor/pdfjs'
New-Item -ItemType Directory -Force -Path $ModelDir,$CactusDir,$PdfDir | Out-Null
function Get-Asset($Url,$Path) {
  Write-Host "Downloading $([IO.Path]::GetFileName($Path)) ..."
  Invoke-WebRequest -Uri $Url -OutFile $Path
}
$ModelRevision = '76c1e9e53381aca8fc3843c636216c96ff220122'
Get-Asset "https://huggingface.co/Cactus-Compute/mirage/resolve/$ModelRevision/mirage.cact" (Join-Path $ModelDir 'mirage.cact')
Get-Asset 'https://raw.githubusercontent.com/Hantuhan/mirage-visual/main/public/vendor/cactus/cactus.js' (Join-Path $CactusDir 'cactus.js')
Get-Asset 'https://raw.githubusercontent.com/Hantuhan/mirage-visual/main/public/vendor/cactus/cactus.wasm' (Join-Path $CactusDir 'cactus.wasm')
$PdfJsVersion = '3.11.174'
Get-Asset "https://cdnjs.cloudflare.com/ajax/libs/pdf.js/$PdfJsVersion/pdf.min.js" (Join-Path $PdfDir 'pdf.min.js')
Get-Asset "https://cdnjs.cloudflare.com/ajax/libs/pdf.js/$PdfJsVersion/pdf.worker.min.js" (Join-Path $PdfDir 'pdf.worker.min.js')
Write-Host "`nAssets downloaded. This folder is now self-contained and can run offline (after the first local server start)."
