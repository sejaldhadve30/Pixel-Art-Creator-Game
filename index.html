<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>PixelForge — Pixel Art Creator</title>
<link href="https://fonts.googleapis.com/css2?family=Press+Start+2P&family=DM+Sans:wght@400;500;600;700&display=swap" rel="stylesheet"/>
<style>
*,*::before,*::after{box-sizing:border-box;margin:0;padding:0}
:root{
  --bg:#1a1025;
  --bg2:#221430;
  --panel:#2a1940;
  --panel2:#331e4d;
  --border:#3d2560;
  --border2:#5a3a8a;
  --accent:#c084fc;
  --accent2:#f0abfc;
  --gold:#fbbf24;
  --pink:#f472b6;
  --cyan:#22d3ee;
  --green:#4ade80;
  --red:#f87171;
  --text:#f3e8ff;
  --text2:#a78bca;
  --text3:#6b4d8a;
  --r:10px;--r2:16px;
}
html,body{height:100%;background:var(--bg);color:var(--text);font-family:'DM Sans',sans-serif;overflow:hidden;user-select:none}

/* ── STARFIELD ── */
body::before{
  content:'';position:fixed;inset:0;
  background:
    radial-gradient(ellipse 60% 40% at 15% 20%, rgba(192,132,252,0.12) 0%, transparent 60%),
    radial-gradient(ellipse 50% 50% at 85% 80%, rgba(244,114,182,0.1) 0%, transparent 60%),
    radial-gradient(ellipse 40% 60% at 50% 50%, rgba(34,211,238,0.05) 0%, transparent 70%);
  pointer-events:none;z-index:0;
}

/* ════════════════════════
   LAYOUT
════════════════════════ */
#app{display:flex;flex-direction:column;height:100vh;position:relative;z-index:1}

/* ── TOP BAR ── */
.topbar{
  height:54px;background:var(--panel);border-bottom:1px solid var(--border);
  display:flex;align-items:center;padding:0 16px;gap:12px;flex-shrink:0;
  box-shadow:0 2px 20px rgba(0,0,0,0.4);
}
.logo{font-family:'Press Start 2P',monospace;font-size:13px;color:var(--accent);
  text-shadow:0 0 12px rgba(192,132,252,.6);letter-spacing:1px;white-space:nowrap;margin-right:8px}
.logo span{color:var(--pink)}
.topbar-sep{width:1px;height:26px;background:var(--border);flex-shrink:0}
.topbar-group{display:flex;align-items:center;gap:6px}
.topbar-label{font-size:10px;font-weight:700;letter-spacing:1.5px;text-transform:uppercase;color:var(--text3)}

.tbtn{padding:7px 14px;border-radius:8px;border:1px solid var(--border);background:var(--panel2);
  color:var(--text2);font-family:'DM Sans',sans-serif;font-size:12px;font-weight:600;
  cursor:pointer;transition:all .18s;white-space:nowrap;display:flex;align-items:center;gap:6px}
.tbtn:hover{border-color:var(--border2);color:var(--text);background:rgba(192,132,252,.1)}
.tbtn:active{transform:scale(.96)}
.tbtn.active{border-color:var(--accent);background:rgba(192,132,252,.15);color:var(--accent)}
.tbtn.danger:hover{border-color:var(--red);color:var(--red);background:rgba(248,113,113,.1)}
.tbtn.success{background:linear-gradient(135deg,rgba(74,222,128,.2),rgba(34,211,238,.2));border-color:var(--green);color:var(--green)}
.tbtn.success:hover{background:linear-gradient(135deg,rgba(74,222,128,.35),rgba(34,211,238,.35))}

.grid-size-select{background:var(--panel2);border:1px solid var(--border);border-radius:8px;
  color:var(--text);font-family:'DM Sans',sans-serif;font-size:12px;font-weight:600;
  padding:6px 10px;outline:none;cursor:pointer;transition:border-color .2s}
.grid-size-select:hover,.grid-size-select:focus{border-color:var(--border2)}

.topbar-right{margin-left:auto;display:flex;align-items:center;gap:8px}

/* ── MAIN AREA ── */
.main{display:flex;flex:1;overflow:hidden}

/* ── LEFT PANEL (TOOLS) ── */
.left-panel{
  width:64px;background:var(--panel);border-right:1px solid var(--border);
  display:flex;flex-direction:column;align-items:center;padding:12px 0;gap:4px;
  flex-shrink:0;overflow-y:auto;
}
.tool-btn{
  width:44px;height:44px;border-radius:var(--r);border:1.5px solid transparent;
  background:transparent;color:var(--text3);font-size:18px;cursor:pointer;
  transition:all .18s;display:flex;align-items:center;justify-content:center;
  position:relative;
}
.tool-btn:hover{background:var(--panel2);color:var(--text2);border-color:var(--border)}
.tool-btn.active{background:rgba(192,132,252,.15);border-color:var(--accent);color:var(--accent);
  box-shadow:0 0 10px rgba(192,132,252,.2)}
.tool-sep{width:32px;height:1px;background:var(--border);margin:4px 0;flex-shrink:0}
.tool-tip{position:absolute;left:54px;top:50%;transform:translateY(-50%);background:var(--panel2);
  border:1px solid var(--border2);border-radius:6px;padding:5px 10px;font-size:11px;font-weight:600;
  color:var(--text);white-space:nowrap;pointer-events:none;opacity:0;transition:opacity .2s;z-index:100}
.tool-btn:hover .tool-tip{opacity:1}

/* ── CANVAS AREA ── */
.canvas-wrap{
  flex:1;display:flex;align-items:center;justify-content:center;
  overflow:hidden;position:relative;background:var(--bg);cursor:crosshair;
}
.canvas-wrap.pan-mode{cursor:grab}
.canvas-wrap.pan-mode:active{cursor:grabbing}

.grid-container{position:relative;display:inline-block}
#pixelCanvas{display:block;image-rendering:pixelated;image-rendering:crisp-edges}
#overlayCanvas{position:absolute;top:0;left:0;pointer-events:none;image-rendering:pixelated}

.canvas-hint{position:absolute;bottom:16px;left:50%;transform:translateX(-50%);
  font-size:11px;color:var(--text3);font-weight:500;pointer-events:none;
  background:rgba(0,0,0,.3);padding:6px 14px;border-radius:40px;
  border:1px solid var(--border);backdrop-filter:blur(8px);transition:opacity .4s}

/* ── RIGHT PANEL (PALETTE + OPTIONS) ── */
.right-panel{
  width:220px;background:var(--panel);border-left:1px solid var(--border);
  display:flex;flex-direction:column;padding:14px;gap:14px;flex-shrink:0;overflow-y:auto;
}
.rp-section{display:flex;flex-direction:column;gap:8px}
.rp-title{font-size:10px;font-weight:700;letter-spacing:2px;text-transform:uppercase;color:var(--text3)}

/* ── COLOR PICKER ── */
.color-preview-row{display:flex;align-items:center;gap:10px}
.color-swatch-big{width:48px;height:48px;border-radius:10px;border:2px solid var(--border2);cursor:pointer;
  transition:transform .15s;flex-shrink:0;box-shadow:0 4px 12px rgba(0,0,0,.4)}
.color-swatch-big:hover{transform:scale(1.06)}
.color-eraser{width:48px;height:48px;border-radius:10px;border:2px solid var(--border);
  background:var(--panel2);display:flex;align-items:center;justify-content:center;
  font-size:20px;cursor:pointer;transition:all .18s;flex-shrink:0}
.color-eraser:hover{border-color:var(--border2)}
.color-eraser.active{border-color:var(--red);background:rgba(248,113,113,.1);box-shadow:0 0 8px rgba(248,113,113,.2)}
.color-hex-input{flex:1;background:var(--panel2);border:1.5px solid var(--border);border-radius:8px;
  padding:8px 10px;font-size:12px;font-weight:600;color:var(--text);font-family:'DM Sans',sans-serif;
  outline:none;width:100%;transition:border-color .2s}
.color-hex-input:focus{border-color:var(--accent)}
input[type="color"]{opacity:0;position:absolute;width:0;height:0}

/* ── PALETTE ── */
.palette-grid{display:grid;grid-template-columns:repeat(8,1fr);gap:4px}
.pal-swatch{width:100%;aspect-ratio:1;border-radius:5px;cursor:pointer;border:2px solid transparent;
  transition:all .15s;position:relative}
.pal-swatch:hover{transform:scale(1.15);z-index:1;box-shadow:0 0 8px rgba(255,255,255,.3)}
.pal-swatch.selected{border-color:white;box-shadow:0 0 0 1px rgba(0,0,0,.5),0 0 8px rgba(255,255,255,.4)}

.add-pal-btn{width:100%;aspect-ratio:1;border-radius:5px;cursor:pointer;border:1.5px dashed var(--border2);
  background:transparent;color:var(--text3);font-size:14px;display:flex;align-items:center;justify-content:center;
  transition:all .15s}
.add-pal-btn:hover{border-color:var(--accent);color:var(--accent);background:rgba(192,132,252,.08)}

/* ── BRUSH SIZE ── */
.brush-sizes{display:flex;gap:6px;align-items:center}
.brush-size-btn{width:36px;height:36px;border-radius:8px;border:1.5px solid var(--border);
  background:var(--panel2);cursor:pointer;display:flex;align-items:center;justify-content:center;
  transition:all .18s}
.brush-size-btn:hover{border-color:var(--border2)}
.brush-size-btn.active{border-color:var(--accent);background:rgba(192,132,252,.1)}
.brush-dot{background:var(--text2);border-radius:50%;flex-shrink:0}

/* ── OPACITY SLIDER ── */
.slider-row{display:flex;align-items:center;gap:8px}
.slider-label{font-size:11px;color:var(--text3);font-weight:600;width:22px}
.slider-val{font-size:11px;color:var(--text2);font-weight:700;width:28px;text-align:right}
input[type=range]{flex:1;appearance:none;height:4px;border-radius:4px;background:var(--border2);outline:none;cursor:pointer}
input[type=range]::-webkit-slider-thumb{appearance:none;width:14px;height:14px;border-radius:50%;background:var(--accent);cursor:pointer;box-shadow:0 0 6px rgba(192,132,252,.5)}

/* ── PRESET PALETTES ── */
.preset-btns{display:flex;gap:6px;flex-wrap:wrap}
.preset-btn{padding:5px 10px;border-radius:6px;border:1px solid var(--border);background:var(--panel2);
  font-size:10px;font-weight:700;color:var(--text2);cursor:pointer;transition:all .18s}
.preset-btn:hover{border-color:var(--border2);color:var(--text)}

/* ── FRAMES ── */
.frames-row{display:flex;gap:6px;overflow-x:auto;padding-bottom:2px}
.frame-thumb{width:44px;height:44px;border-radius:6px;border:1.5px solid var(--border);
  background:var(--panel2);cursor:pointer;flex-shrink:0;image-rendering:pixelated;transition:all .18s;
  position:relative;overflow:hidden}
.frame-thumb:hover{border-color:var(--border2)}
.frame-thumb.active{border-color:var(--accent);box-shadow:0 0 8px rgba(192,132,252,.3)}
.frame-thumb canvas{width:100%;height:100%;image-rendering:pixelated}
.add-frame-btn{width:44px;height:44px;border-radius:6px;border:1.5px dashed var(--border2);
  background:transparent;color:var(--text3);font-size:18px;display:flex;align-items:center;
  justify-content:center;cursor:pointer;flex-shrink:0;transition:all .18s}
.add-frame-btn:hover{border-color:var(--accent);color:var(--accent)}

/* ── ANIMATION PREVIEW ── */
.anim-preview-wrap{display:flex;flex-direction:column;gap:8px}
.anim-canvas-wrap{display:flex;justify-content:center;background:var(--panel2);border:1px solid var(--border);
  border-radius:8px;padding:8px}
#animCanvas{image-rendering:pixelated;border-radius:4px}
.anim-controls{display:flex;gap:6px;align-items:center}
.anim-fps-input{width:44px;background:var(--panel2);border:1px solid var(--border);border-radius:6px;
  padding:5px 6px;font-size:12px;font-weight:600;color:var(--text);font-family:'DM Sans',sans-serif;
  outline:none;text-align:center}

/* ── ZOOM ── */
.zoom-controls{display:flex;align-items:center;gap:6px}
.zoom-btn{width:28px;height:28px;border-radius:6px;border:1px solid var(--border);background:var(--panel2);
  color:var(--text2);font-size:14px;font-weight:700;cursor:pointer;display:flex;align-items:center;
  justify-content:center;transition:all .18s}
.zoom-btn:hover{border-color:var(--border2);color:var(--text)}
.zoom-label{font-size:12px;font-weight:700;color:var(--text2);width:40px;text-align:center}

/* ── TOAST NOTIFICATION ── */
.toast{position:fixed;bottom:24px;left:50%;transform:translateX(-50%) translateY(80px);
  background:var(--panel2);border:1px solid var(--border2);border-radius:12px;
  padding:12px 20px;font-size:13px;font-weight:600;color:var(--text);
  backdrop-filter:blur(10px);z-index:999;transition:transform .3s ease,opacity .3s ease;opacity:0}
.toast.show{transform:translateX(-50%) translateY(0);opacity:1}

/* ── MODAL ── */
.modal-bg{display:none;position:fixed;inset:0;background:rgba(0,0,0,.7);
  backdrop-filter:blur(6px);z-index:500;align-items:center;justify-content:center}
.modal-bg.open{display:flex;animation:fadeIn .2s ease}
@keyframes fadeIn{from{opacity:0}to{opacity:1}}
.modal{background:var(--panel);border:1px solid var(--border2);border-radius:var(--r2);
  padding:28px;max-width:420px;width:90%;animation:popIn .25s cubic-bezier(.16,1,.3,1)}
@keyframes popIn{from{opacity:0;transform:scale(.9)}to{opacity:1;transform:scale(1)}}
.modal h3{font-family:'Press Start 2P',monospace;font-size:12px;color:var(--accent);margin-bottom:16px}
.modal-btns{display:flex;gap:10px;margin-top:20px;flex-wrap:wrap}
.modal-btn{flex:1;padding:11px;border-radius:10px;border:1px solid var(--border2);
  background:var(--panel2);color:var(--text2);font-family:'DM Sans',sans-serif;
  font-size:13px;font-weight:700;cursor:pointer;transition:all .18s;min-width:100px}
.modal-btn:hover{border-color:var(--accent);color:var(--accent);background:rgba(192,132,252,.1)}
.modal-btn.primary{background:linear-gradient(135deg,rgba(192,132,252,.3),rgba(244,114,182,.2));
  border-color:var(--accent);color:var(--text)}
.export-preview{width:100%;image-rendering:pixelated;border:1px solid var(--border);
  border-radius:8px;background:var(--checkerboard,#111);margin-bottom:16px}
.export-sizes{display:flex;gap:8px;flex-wrap:wrap}
.export-size-btn{padding:8px 14px;border-radius:8px;border:1px solid var(--border);
  background:var(--panel2);color:var(--text2);font-size:12px;font-weight:700;cursor:pointer;transition:all .18s}
.export-size-btn.active{border-color:var(--accent);color:var(--accent)}
.export-size-btn:hover{border-color:var(--border2);color:var(--text)}

/* ── SCROLLBAR ── */
::-webkit-scrollbar{width:4px;height:4px}
::-webkit-scrollbar-track{background:transparent}
::-webkit-scrollbar-thumb{background:var(--border2);border-radius:4px}

/* ── MEDIA ── */
@media(max-width:768px){
  .right-panel{width:180px}
  .left-panel{width:52px}
  .logo{font-size:10px}
  .topbar-group{display:none}
}
@media(max-width:560px){
  .right-panel{display:none}
}

/* ── CHECKERBOARD for transparent bg ── */
.checkerboard{
  background-image:
    linear-gradient(45deg,#333 25%,transparent 25%),
    linear-gradient(-45deg,#333 25%,transparent 25%),
    linear-gradient(45deg,transparent 75%,#333 75%),
    linear-gradient(-45deg,transparent 75%,#333 75%);
  background-size:12px 12px;background-position:0 0,0 6px,6px -6px,-6px 0px;
  background-color:#222;
}

/* ── PIXEL SPARKLE anim ── */
@keyframes sparkle{0%{transform:scale(0) rotate(0);opacity:1}100%{transform:scale(1.5) rotate(180deg);opacity:0}}
.sparkle{position:fixed;pointer-events:none;font-size:12px;animation:sparkle .5s ease forwards;z-index:200}
</style>
</head>
<body>
<div id="app">

<!-- ════ TOP BAR ════ -->
<div class="topbar">
  <div class="logo">Pixel<span>Forge</span></div>
  <div class="topbar-sep"></div>

  <div class="topbar-group">
    <span class="topbar-label">Size</span>
    <select class="grid-size-select" id="gridSizeSelect" onchange="changeGridSize(this.value)">
      <option value="8">8×8</option>
      <option value="16" selected>16×16</option>
      <option value="32">32×32</option>
      <option value="48">48×48</option>
      <option value="64">64×64</option>
    </select>
  </div>

  <div class="topbar-sep"></div>
  <div class="topbar-group">
    <div class="zoom-controls">
      <button class="zoom-btn" onclick="setZoom(zoom-1)">−</button>
      <span class="zoom-label" id="zoomLabel">×16</span>
      <button class="zoom-btn" onclick="setZoom(zoom+1)">+</button>
    </div>
  </div>

  <div class="topbar-sep"></div>
  <div class="topbar-group">
    <button class="tbtn" onclick="undo()">↩ Undo</button>
    <button class="tbtn" onclick="redo()">↪ Redo</button>
  </div>

  <div class="topbar-right">
    <button class="tbtn" id="animToggleBtn" onclick="toggleAnimPanel()">🎬 Animate</button>
    <button class="tbtn" onclick="openExport()">💾 Export</button>
    <button class="tbtn danger" onclick="confirmClear()">🗑 Clear</button>
  </div>
</div>

<!-- ════ MAIN ════ -->
<div class="main">

  <!-- LEFT TOOLS -->
  <div class="left-panel">
    <button class="tool-btn active" id="tool-draw" onclick="setTool('draw')" title="Draw">
      ✏️<span class="tool-tip">Draw (D)</span>
    </button>
    <button class="tool-btn" id="tool-erase" onclick="setTool('erase')" title="Erase">
      🧹<span class="tool-tip">Erase (E)</span>
    </button>
    <button class="tool-btn" id="tool-fill" onclick="setTool('fill')" title="Fill">
      🪣<span class="tool-tip">Fill (F)</span>
    </button>
    <button class="tool-btn" id="tool-eyedrop" onclick="setTool('eyedrop')" title="Eyedropper">
      💉<span class="tool-tip">Eyedropper (I)</span>
    </button>
    <button class="tool-btn" id="tool-line" onclick="setTool('line')" title="Line">
      ╱<span style="font-style:normal"><span class="tool-tip">Line (L)</span></span>
    </button>
    <button class="tool-btn" id="tool-rect" onclick="setTool('rect')" title="Rectangle">
      ▭<span class="tool-tip">Rectangle (R)</span>
    </button>
    <button class="tool-btn" id="tool-circle" onclick="setTool('circle')" title="Circle">
      ◯<span class="tool-tip">Circle (C)</span>
    </button>
    <div class="tool-sep"></div>
    <button class="tool-btn" id="tool-select" onclick="setTool('select')" title="Select">
      ⬚<span class="tool-tip">Select (S)</span>
    </button>
    <button class="tool-btn" id="tool-move" onclick="setTool('move')" title="Move">
      ✥<span class="tool-tip">Move (M)</span>
    </button>
    <div class="tool-sep"></div>
    <button class="tool-btn" onclick="flipH()">↔️<span class="tool-tip">Flip H</span></button>
    <button class="tool-btn" onclick="flipV()">↕️<span class="tool-tip">Flip V</span></button>
    <button class="tool-btn" onclick="rotateCanvas()">🔄<span class="tool-tip">Rotate 90°</span></button>
  </div>

  <!-- CANVAS -->
  <div class="canvas-wrap checkerboard" id="canvasWrap">
    <div class="grid-container" id="gridContainer">
      <canvas id="pixelCanvas"></canvas>
      <canvas id="overlayCanvas"></canvas>
    </div>
    <div class="canvas-hint" id="canvasHint">✏️ Click & drag to draw · Scroll to zoom · Middle-click to pan</div>
  </div>

  <!-- RIGHT PANEL -->
  <div class="right-panel">

    <!-- COLOR -->
    <div class="rp-section">
      <div class="rp-title">🎨 Color</div>
      <div class="color-preview-row">
        <div class="color-swatch-big" id="colorSwatch" onclick="openColorPicker()" title="Pick color"></div>
        <div class="color-eraser" id="eraserBtn" onclick="toggleEraser()" title="Eraser">🧹</div>
      </div>
      <input type="text" class="color-hex-input" id="hexInput" value="#c084fc" placeholder="#RRGGBB" oninput="hexChanged(this.value)" maxlength="7"/>
      <input type="color" id="nativeColorPicker" oninput="nativeColorChanged(this.value)"/>
    </div>

    <div style="height:1px;background:var(--border)"></div>

    <!-- PALETTE -->
    <div class="rp-section">
      <div class="rp-title">🎭 Palette</div>
      <div class="preset-btns" id="presetBtns"></div>
      <div class="palette-grid" id="paletteGrid"></div>
    </div>

    <div style="height:1px;background:var(--border)"></div>

    <!-- BRUSH -->
    <div class="rp-section">
      <div class="rp-title">🖌 Brush</div>
      <div class="brush-sizes" id="brushSizes"></div>
      <div class="slider-row">
        <span class="slider-label">💧</span>
        <input type="range" id="opacitySlider" min="10" max="100" value="100" oninput="setOpacity(this.value)"/>
        <span class="slider-val" id="opacityVal">100%</span>
      </div>
    </div>

    <div style="height:1px;background:var(--border)"></div>

    <!-- FRAMES -->
    <div class="rp-section" id="framesSection">
      <div class="rp-title">🎬 Frames</div>
      <div class="frames-row" id="framesRow">
        <button class="add-frame-btn" onclick="addFrame()" title="Add frame">+</button>
      </div>
      <div class="anim-preview-wrap" id="animSection" style="display:none">
        <div class="anim-canvas-wrap">
          <canvas id="animCanvas" width="64" height="64"></canvas>
        </div>
        <div class="anim-controls">
          <button class="tbtn" id="playBtn" onclick="togglePlay()" style="font-size:11px;padding:6px 10px">▶ Play</button>
          <input class="anim-fps-input" id="fpsInput" type="number" value="4" min="1" max="24" onchange="setFPS(this.value)"/>
          <span style="font-size:11px;color:var(--text3)">FPS</span>
        </div>
      </div>
    </div>

  </div>
</div>
</div>

<!-- EXPORT MODAL -->
<div class="modal-bg" id="exportModal">
  <div class="modal">
    <h3>💾 Export Art</h3>
    <canvas id="exportPreview" class="export-preview" width="128" height="128" style="max-height:200px;object-fit:contain"></canvas>
    <div class="export-sizes" id="exportSizes">
      <button class="export-size-btn active" onclick="setExportScale(1,this)">1×</button>
      <button class="export-size-btn" onclick="setExportScale(4,this)">4×</button>
      <button class="export-size-btn" onclick="setExportScale(8,this)">8×</button>
      <button class="export-size-btn" onclick="setExportScale(16,this)">16×</button>
    </div>
    <div class="modal-btns">
      <button class="modal-btn primary" onclick="downloadPNG()">📥 Download PNG</button>
      <button class="modal-btn" onclick="copyToClipboard()">📋 Copy</button>
      <button class="modal-btn" onclick="closeExport()">✕ Close</button>
    </div>
  </div>
</div>

<!-- CLEAR CONFIRM MODAL -->
<div class="modal-bg" id="clearModal">
  <div class="modal">
    <h3>🗑 Clear Canvas?</h3>
    <p style="font-size:13px;color:var(--text2);line-height:1.6">This will erase all pixels on the current frame. This action can be undone.</p>
    <div class="modal-btns">
      <button class="modal-btn" style="border-color:var(--red);color:var(--red)" onclick="clearCanvas();closeModals()">Yes, Clear</button>
      <button class="modal-btn primary" onclick="closeModals()">Cancel</button>
    </div>
  </div>
</div>

<div class="toast" id="toast"></div>

<script>
// ══════════════════════════════════════════════
//   CONSTANTS & STATE
// ══════════════════════════════════════════════
const PRESETS={
  'NES':['#000000','#fcfcfc','#f8f8f8','#bcbcbc','#7c7c7c','#a4e4fc','#3cbcfc','#0078f8','#0000fc','#b8b8f8','#6888fc','#0058f8','#00e800','#58d854','#b8f818','#f8f800','#fca044','#fc7460','#f83800','#e40058','#f878f8','#941494','#ab0023'],
  'PICO8':['#000000','#1d2b53','#7e2553','#008751','#ab5236','#5f574f','#c2c3c7','#fff1e8','#ff004d','#ffa300','#ffec27','#00e436','#29adff','#83769c','#ff77a8','#ffccaa'],
  'Pastel':['#ffadad','#ffd6a5','#fdffb6','#caffbf','#9bf6ff','#a0c4ff','#bdb2ff','#ffc6ff','#ffffff','#f7c59f','#efefd0','#95d5b2','#74c69d','#52b788','#40916c','#2d6a4f'],
  'Neon':['#ff0080','#ff4500','#ffff00','#00ff41','#00ffff','#0080ff','#8000ff','#ff00ff','#ffffff','#ff6666','#ffaa44','#ffffaa','#44ffaa','#44ddff','#aa88ff','#000000'],
  'Earth':['#3d2b1f','#6b4226','#a0522d','#cd853f','#deb887','#f5deb3','#fffacd','#90ee90','#228b22','#006400','#87ceeb','#4169e1','#1e3a5f','#708090','#c0c0c0','#ffffff'],
};

let gridSize=16,zoom=18,tool='draw',currentColor='#c084fc',erasing=false,brushSize=1,opacity=1;
let isDrawing=false,startX=0,startY=0,lastX=-1,lastY=-1;
let frames=[],currentFrame=0,animPlaying=false,animInterval=null,fps=4;
let undoStack=[],redoStack=[];
let paletteColors=[...PRESETS['NES'].slice(0,24)];
let selectedPaletteIdx=0;
let exportScale=1;
let panMode=false,panStartX=0,panStartY=0,panScrollX=0,panScrollY=0;

const mainCanvas=document.getElementById('pixelCanvas');
const overlayCanvas=document.getElementById('overlayCanvas');
const ctx=mainCanvas.getContext('2d');
const octx=overlayCanvas.getContext('2d');

// ══════════════════════════════════════════════
//   INIT
// ══════════════════════════════════════════════
function init(){
  setGridSize(16);
  buildBrushSizes();
  buildPresetBtns();
  buildPalette();
  updateColorSwatch();
  addFrame(true);
  setupCanvasEvents();
  setupKeyboard();
  hideHintAfterDelay();
}

function setGridSize(n){
  gridSize=n;
  const canvasWrap=document.getElementById('canvasWrap');
  const maxW=canvasWrap.offsetWidth-80,maxH=canvasWrap.offsetHeight-80;
  zoom=Math.max(4,Math.min(32,Math.floor(Math.min(maxW,maxH)/n)));
  updateZoom();
}

function changeGridSize(n){
  n=parseInt(n);
  if(!confirm(`Change grid to ${n}×${n}? This will clear all frames.`))return;
  gridSize=n;frames=[];currentFrame=0;undoStack=[];redoStack=[];
  const canvasWrap=document.getElementById('canvasWrap');
  const maxW=canvasWrap.offsetWidth-80,maxH=canvasWrap.offsetHeight-80;
  zoom=Math.max(4,Math.min(32,Math.floor(Math.min(maxW,maxH)/n)));
  updateZoom();
  addFrame(true);
  renderFrameThumbs();
}

function updateZoom(){
  const size=gridSize*zoom;
  mainCanvas.width=size;mainCanvas.height=size;
  overlayCanvas.width=size;overlayCanvas.height=size;
  document.getElementById('zoomLabel').textContent=`×${zoom}`;
  redrawAll();
}

function setZoom(z){
  zoom=Math.max(2,Math.min(48,z));
  updateZoom();
}

// ── FRAME MANAGEMENT ──
function newPixelData(){return new Uint32Array(gridSize*gridSize);}

function addFrame(first=false){
  const data=newPixelData();
  if(first){frames=[{data}];currentFrame=0;}
  else{
    pushUndo();
    frames.splice(currentFrame+1,0,{data});
    currentFrame++;
  }
  renderFrameThumbs();
  redrawAll();
  if(frames.length>1)document.getElementById('animSection').style.display='flex';
}

function switchFrame(i){
  currentFrame=i;
  renderFrameThumbs();
  redrawAll();
}

function renderFrameThumbs(){
  const row=document.getElementById('framesRow');
  row.innerHTML='';
  frames.forEach((f,i)=>{
    const div=document.createElement('div');
    div.className='frame-thumb'+(i===currentFrame?' active':'');
    div.onclick=()=>switchFrame(i);
    const c=document.createElement('canvas');
    c.width=gridSize;c.height=gridSize;
    const cx=c.getContext('2d');
    renderToCtx(cx,f.data,gridSize);
    div.appendChild(c);
    if(frames.length>1){
      const del=document.createElement('span');
      del.textContent='×';del.style.cssText='position:absolute;top:2px;right:3px;font-size:10px;color:#f87171;opacity:0;transition:.15s';
      div.onmouseenter=()=>del.style.opacity='1';
      div.onmouseleave=()=>del.style.opacity='0';
      del.onclick=(e)=>{e.stopPropagation();deleteFrame(i);};
      div.appendChild(del);
    }
    row.appendChild(div);
  });
  const addBtn=document.createElement('button');
  addBtn.className='add-frame-btn';addBtn.textContent='+';addBtn.title='Add frame';
  addBtn.onclick=addFrame;row.appendChild(addBtn);
  if(frames.length>1)document.getElementById('animSection').style.display='flex';
  updateAnimPreview();
}

function deleteFrame(i){
  if(frames.length<=1)return;
  frames.splice(i,1);
  currentFrame=Math.min(currentFrame,frames.length-1);
  renderFrameThumbs();redrawAll();
}

// ── DRAWING ──
function hexToRgba(hex){
  const r=parseInt(hex.slice(1,3),16),g=parseInt(hex.slice(3,5),16),b=parseInt(hex.slice(5,7),16);
  return [r,g,b,Math.round(opacity*255)];
}
function rgbaToU32(r,g,b,a){return (a<<24)|(b<<16)|(g<<8)|r;}
function u32ToHex(v){if(!v)return null;const a=(v>>>24)&255,b=(v>>>16)&255,g=(v>>>8)&255,r=v&255;return `rgba(${r},${g},${b},${a/255})`;}

function getPixel(data,x,y){if(x<0||y<0||x>=gridSize||y>=gridSize)return 0;return data[y*gridSize+x];}
function setPixel(data,x,y,col){if(x<0||y<0||x>=gridSize||y>=gridSize)return;data[y*gridSize+x]=col;}

function paintPixel(x,y){
  if(erasing||tool==='erase'){setPixel(frames[currentFrame].data,x,y,0);return;}
  const [r,g,b,a]=hexToRgba(currentColor);
  setPixel(frames[currentFrame].data,x,y,rgbaToU32(r,g,b,a));
}

function paintBrush(px,py){
  const half=Math.floor(brushSize/2);
  for(let dy=-half;dy<=half;dy++)for(let dx=-half;dx<=half;dx++){
    if(brushSize>1&&Math.sqrt(dx*dx+dy*dy)>half+.5)continue;
    paintPixel(px+dx,py+dy);
  }
}

function floodFill(x,y,newColorHex){
  const data=frames[currentFrame].data;
  const target=getPixel(data,x,y);
  const [r,g,b,a]=hexToRgba(newColorHex);
  const newCol=rgbaToU32(r,g,b,a);
  if(target===newCol)return;
  const stack=[[x,y]];
  while(stack.length){
    const [cx,cy]=stack.pop();
    if(getPixel(data,cx,cy)!==target)continue;
    setPixel(data,cx,cy,newCol);
    if(cx>0)stack.push([cx-1,cy]);
    if(cx<gridSize-1)stack.push([cx+1,cy]);
    if(cy>0)stack.push([cx,cy-1]);
    if(cy<gridSize-1)stack.push([cx,cy+1]);
  }
}

function drawLine(x0,y0,x1,y1,data){
  let dx=Math.abs(x1-x0),dy=Math.abs(y1-y0),sx=x0<x1?1:-1,sy=y0<y1?1:-1,err=dx-dy;
  while(true){
    if(erasing||tool==='erase')setPixel(data,x0,y0,0);
    else{const[r,g,b,a]=hexToRgba(currentColor);setPixel(data,x0,y0,rgbaToU32(r,g,b,a));}
    if(x0===x1&&y0===y1)break;
    const e2=2*err;if(e2>-dy){err-=dy;x0+=sx;}if(e2<dx){err+=dx;y0+=sy;}
  }
}

function drawRect(x0,y0,x1,y1,data,fill=false){
  const lx=Math.min(x0,x1),rx=Math.max(x0,x1),ty=Math.min(y0,y1),by=Math.max(y0,y1);
  for(let y=ty;y<=by;y++)for(let x=lx;x<=rx;x++){
    if(fill||x===lx||x===rx||y===ty||y===by){
      if(erasing)setPixel(data,x,y,0);
      else{const[r,g,b,a]=hexToRgba(currentColor);setPixel(data,x,y,rgbaToU32(r,g,b,a));}
    }
  }
}

function drawCircle(x0,y0,x1,y1,data){
  const cx=(x0+x1)/2,cy=(y0+y1)/2;
  const rx=Math.abs(x1-x0)/2,ry=Math.abs(y1-y0)/2;
  for(let y=Math.floor(cy-ry);y<=Math.ceil(cy+ry);y++){
    for(let x=Math.floor(cx-rx);x<=Math.ceil(cx+rx);x++){
      const dx=(x-cx)/rx,dy=(y-cy)/ry;
      if(dx*dx+dy*dy<=1){
        if(erasing)setPixel(data,x,y,0);
        else{const[r,g,b,a]=hexToRgba(currentColor);setPixel(data,x,y,rgbaToU32(r,g,b,a));}
      }
    }
  }
}

// ── RENDER ──
function renderToCtx(cx,data,size,cellSize=1){
  cx.clearRect(0,0,cx.canvas.width,cx.canvas.height);
  const idata=cx.createImageData(size,size);
  const buf=new Uint32Array(idata.data.buffer);
  for(let i=0;i<data.length;i++){
    const v=data[i];if(!v)continue;
    const a=(v>>>24)&255,b=(v>>>16)&255,g=(v>>>8)&255,r=v&255;
    buf[i]=((255)<<24)|(Math.round(b*a/255)<<16)|(Math.round(g*a/255)<<8)|Math.round(r*a/255);
    // premultiplied alpha — actually just use straight
    buf[i]=(a<<24)|(b<<16)|(g<<8)|r;
  }
  // create temp canvas for scaling
  const tmp=document.createElement('canvas');tmp.width=size;tmp.height=size;
  tmp.getContext('2d').putImageData(idata,0,0);
  if(cellSize===1){cx.drawImage(tmp,0,0);}
  else{cx.imageSmoothingEnabled=false;cx.drawImage(tmp,0,0,size*cellSize,size*cellSize);}
}

function redrawAll(){
  const data=frames[currentFrame]?.data;
  if(!data)return;
  ctx.clearRect(0,0,mainCanvas.width,mainCanvas.height);

  // Draw grid lines
  ctx.strokeStyle='rgba(255,255,255,0.06)';ctx.lineWidth=.5;
  for(let i=0;i<=gridSize;i++){
    const p=i*zoom;
    ctx.beginPath();ctx.moveTo(p,0);ctx.lineTo(p,mainCanvas.height);ctx.stroke();
    ctx.beginPath();ctx.moveTo(0,p);ctx.lineTo(mainCanvas.width,p);ctx.stroke();
  }

  // Draw pixels
  const idata=ctx.createImageData(mainCanvas.width,mainCanvas.height);
  const buf32=new Uint32Array(idata.data.buffer);
  for(let py=0;py<gridSize;py++){
    for(let px=0;px<gridSize;px++){
      const v=data[py*gridSize+px];if(!v)continue;
      const a=(v>>>24)&255,b=(v>>>16)&255,g=(v>>>8)&255,r=v&255;
      const col=(a<<24)|(b<<16)|(g<<8)|r;
      for(let dy=0;dy<zoom;dy++)for(let dx=0;dx<zoom;dx++)
        buf32[(py*zoom+dy)*mainCanvas.width+(px*zoom+dx)]=col;
    }
  }
  ctx.putImageData(idata,0,0);

  // Re-draw grid on top (subtle)
  ctx.strokeStyle='rgba(255,255,255,0.04)';ctx.lineWidth=1;
  for(let i=0;i<=gridSize;i++){
    const p=i*zoom+.5;
    ctx.beginPath();ctx.moveTo(p,0);ctx.lineTo(p,mainCanvas.height);ctx.stroke();
    ctx.beginPath();ctx.moveTo(0,p);ctx.lineTo(mainCanvas.width,p);ctx.stroke();
  }
}

function canvasXYtoGrid(e){
  const rect=mainCanvas.getBoundingClientRect();
  const x=Math.floor((e.clientX-rect.left)/zoom);
  const y=Math.floor((e.clientY-rect.top)/zoom);
  return [x,y];
}

// ── EVENTS ──
function setupCanvasEvents(){
  const wrap=document.getElementById('canvasWrap');

  mainCanvas.addEventListener('mousedown',onMouseDown);
  mainCanvas.addEventListener('mousemove',onMouseMove);
  document.addEventListener('mouseup',onMouseUp);
  mainCanvas.addEventListener('contextmenu',e=>e.preventDefault());
  mainCanvas.addEventListener('mouseleave',()=>{octx.clearRect(0,0,overlayCanvas.width,overlayCanvas.height);});

  // touch
  mainCanvas.addEventListener('touchstart',e=>{e.preventDefault();const t=e.touches[0];onMouseDown({clientX:t.clientX,clientY:t.clientY,button:0});},{passive:false});
  mainCanvas.addEventListener('touchmove',e=>{e.preventDefault();const t=e.touches[0];onMouseMove({clientX:t.clientX,clientY:t.clientY});},{passive:false});
  mainCanvas.addEventListener('touchend',e=>{e.preventDefault();onMouseUp();},{passive:false});

  // scroll to zoom
  wrap.addEventListener('wheel',e=>{
    e.preventDefault();
    setZoom(zoom+(e.deltaY<0?1:-1));
  },{passive:false});

  // middle mouse pan
  mainCanvas.addEventListener('mousedown',e=>{
    if(e.button===1){e.preventDefault();panMode=true;panStartX=e.clientX+wrap.scrollLeft;panStartY=e.clientY+wrap.scrollTop;}
  });
  document.addEventListener('mousemove',e=>{
    if(panMode){wrap.scrollLeft=panStartX-e.clientX;wrap.scrollTop=panStartY-e.clientY;}
  });
  document.addEventListener('mouseup',e=>{if(e.button===1)panMode=false;});
}

let shapeStartData=null;

function onMouseDown(e){
  if(panMode)return;
  const[x,y]=canvasXYtoGrid(e);
  if(x<0||y<0||x>=gridSize||y>=gridSize)return;
  isDrawing=true;startX=x;startY=y;lastX=x;lastY=y;
  pushUndo();

  if(tool==='eyedrop'){pickColor(x,y);return;}
  if(tool==='fill'){floodFill(x,y,currentColor);redrawAll();return;}
  if(tool==='line'||tool==='rect'||tool==='circle'){shapeStartData=new Uint32Array(frames[currentFrame].data);return;}

  paintBrush(x,y);
  redrawAll();
  spawnSparkle(e.clientX,e.clientY);
}

function onMouseMove(e){
  if(!isDrawing)return;
  const[x,y]=canvasXYtoGrid(e);
  if(x<0||y<0||x>=gridSize||y>=gridSize)return;

  if(tool==='line'){
    frames[currentFrame].data.set(shapeStartData);
    drawLine(startX,startY,x,y,frames[currentFrame].data);
    redrawAll();lastX=x;lastY=y;return;
  }
  if(tool==='rect'){
    frames[currentFrame].data.set(shapeStartData);
    drawRect(startX,startY,x,y,frames[currentFrame].data);
    redrawAll();lastX=x;lastY=y;return;
  }
  if(tool==='circle'){
    frames[currentFrame].data.set(shapeStartData);
    drawCircle(startX,startY,x,y,frames[currentFrame].data);
    redrawAll();lastX=x;lastY=y;return;
  }

  if(x===lastX&&y===lastY)return;
  // Interpolate for smooth lines
  interpolate(lastX,lastY,x,y);
  lastX=x;lastY=y;
  redrawAll();
}

function interpolate(x0,y0,x1,y1){
  const dx=Math.abs(x1-x0),dy=Math.abs(y1-y0);
  const sx=x0<x1?1:-1,sy=y0<y1?1:-1;
  let err=dx-dy;
  while(x0!==x1||y0!==y1){
    paintBrush(x0,y0);
    const e2=2*err;
    if(e2>-dy){err-=dy;x0+=sx;}
    if(e2<dx){err+=dx;y0+=sy;}
  }
  paintBrush(x1,y1);
}

function onMouseUp(){
  if(!isDrawing)return;
  isDrawing=false;shapeStartData=null;
  renderFrameThumbs();
  updateAnimPreview();
}

// ── UNDO/REDO ──
function pushUndo(){
  undoStack.push(frames.map(f=>({data:new Uint32Array(f.data)})));
  if(undoStack.length>50)undoStack.shift();
  redoStack=[];
}
function undo(){
  if(!undoStack.length)return;
  redoStack.push(frames.map(f=>({data:new Uint32Array(f.data)})));
  const state=undoStack.pop();
  frames=state;currentFrame=Math.min(currentFrame,frames.length-1);
  renderFrameThumbs();redrawAll();
}
function redo(){
  if(!redoStack.length)return;
  undoStack.push(frames.map(f=>({data:new Uint32Array(f.data)})));
  const state=redoStack.pop();
  frames=state;currentFrame=Math.min(currentFrame,frames.length-1);
  renderFrameThumbs();redrawAll();
}

// ── TOOLS ──
function setTool(t){
  tool=t;
  document.querySelectorAll('.tool-btn').forEach(b=>b.classList.remove('active'));
  const btn=document.getElementById('tool-'+t);if(btn)btn.classList.add('active');
  if(t!=='erase'){erasing=false;document.getElementById('eraserBtn').classList.remove('active');}
  updateCursor();
}
function toggleEraser(){
  erasing=!erasing;
  document.getElementById('eraserBtn').classList.toggle('active',erasing);
  if(erasing){tool='erase';document.getElementById('tool-erase')?.classList.add('active');}
  else{setTool('draw');}
}
function updateCursor(){
  mainCanvas.style.cursor=tool==='eyedrop'?'crosshair':tool==='fill'?'cell':'crosshair';
}

// ── COLOR ──
function updateColorSwatch(){
  document.getElementById('colorSwatch').style.background=currentColor;
  document.getElementById('hexInput').value=currentColor;
  document.getElementById('nativeColorPicker').value=currentColor;
  erasing=false;
  document.getElementById('eraserBtn').classList.remove('active');
}
function openColorPicker(){document.getElementById('nativeColorPicker').click();}
function nativeColorChanged(v){currentColor=v;document.getElementById('hexInput').value=v;document.getElementById('colorSwatch').style.background=v;}
function hexChanged(v){
  if(/^#[0-9a-fA-F]{6}$/.test(v)){currentColor=v;document.getElementById('colorSwatch').style.background=v;document.getElementById('nativeColorPicker').value=v;}
}
function pickColor(x,y){
  const v=frames[currentFrame].data[y*gridSize+x];
  if(!v)return;
  const r=v&255,g=(v>>8)&255,b=(v>>16)&255;
  currentColor=`#${r.toString(16).padStart(2,'0')}${g.toString(16).padStart(2,'0')}${b.toString(16).padStart(2,'0')}`;
  updateColorSwatch();setTool('draw');
}
function setOpacity(v){opacity=v/100;document.getElementById('opacityVal').textContent=v+'%';}

// ── PALETTE ──
const PALETTE_SETS=['NES','PICO8','Pastel','Neon','Earth'];
function buildPresetBtns(){
  const wrap=document.getElementById('presetBtns');
  PALETTE_SETS.forEach(name=>{
    const btn=document.createElement('button');
    btn.className='preset-btn';btn.textContent=name;
    btn.onclick=()=>{paletteColors=[...PRESETS[name].slice(0,24)];buildPalette();};
    wrap.appendChild(btn);
  });
}
function buildPalette(){
  const grid=document.getElementById('paletteGrid');
  grid.innerHTML='';
  paletteColors.forEach((c,i)=>{
    const s=document.createElement('div');
    s.className='pal-swatch'+(i===selectedPaletteIdx?' selected':'');
    s.style.background=c;
    s.title=c;
    s.onclick=()=>{selectedPaletteIdx=i;currentColor=c;updateColorSwatch();buildPalette();};
    s.ondblclick=()=>{
      const inp=document.createElement('input');inp.type='color';inp.value=c;
      inp.oninput=ev=>{paletteColors[i]=ev.target.value;if(selectedPaletteIdx===i){currentColor=ev.target.value;updateColorSwatch();}buildPalette();};
      inp.click();
    };
    grid.appendChild(s);
  });
  const addBtn=document.createElement('div');
  addBtn.className='add-pal-btn';addBtn.textContent='+';addBtn.title='Add color';
  addBtn.onclick=()=>{
    const inp=document.createElement('input');inp.type='color';inp.value='#ffffff';
    inp.onchange=ev=>{paletteColors.push(ev.target.value);buildPalette();};inp.click();
  };
  grid.appendChild(addBtn);
}

// ── BRUSH SIZES ──
const BRUSH_SIZES=[1,2,3,5];
function buildBrushSizes(){
  const wrap=document.getElementById('brushSizes');
  BRUSH_SIZES.forEach(s=>{
    const btn=document.createElement('div');
    btn.className='brush-size-btn'+(s===brushSize?' active':'');
    const dot=document.createElement('div');
    dot.className='brush-dot';
    const sz=s===1?4:s===2?7:s===3?10:14;
    dot.style.cssText=`width:${sz}px;height:${sz}px`;
    btn.appendChild(dot);
    btn.title=s+'px';
    btn.onclick=()=>{brushSize=s;document.querySelectorAll('.brush-size-btn').forEach(b=>b.classList.remove('active'));btn.classList.add('active');};
    wrap.appendChild(btn);
  });
}

// ── TRANSFORMS ──
function flipH(){
  pushUndo();
  const d=frames[currentFrame].data,n=new Uint32Array(d.length);
  for(let y=0;y<gridSize;y++)for(let x=0;x<gridSize;x++)n[y*gridSize+(gridSize-1-x)]=d[y*gridSize+x];
  frames[currentFrame].data=n;renderFrameThumbs();redrawAll();showToast('↔️ Flipped Horizontal');
}
function flipV(){
  pushUndo();
  const d=frames[currentFrame].data,n=new Uint32Array(d.length);
  for(let y=0;y<gridSize;y++)for(let x=0;x<gridSize;x++)n[(gridSize-1-y)*gridSize+x]=d[y*gridSize+x];
  frames[currentFrame].data=n;renderFrameThumbs();redrawAll();showToast('↕️ Flipped Vertical');
}
function rotateCanvas(){
  pushUndo();
  const d=frames[currentFrame].data,n=new Uint32Array(d.length);
  for(let y=0;y<gridSize;y++)for(let x=0;x<gridSize;x++)n[x*gridSize+(gridSize-1-y)]=d[y*gridSize+x];
  frames[currentFrame].data=n;renderFrameThumbs();redrawAll();showToast('🔄 Rotated 90°');
}

// ── CLEAR ──
function clearCanvas(){pushUndo();frames[currentFrame].data=newPixelData();renderFrameThumbs();redrawAll();}
function confirmClear(){document.getElementById('clearModal').classList.add('open');}

// ── ANIMATION ──
function toggleAnimPanel(){
  const sec=document.getElementById('animSection');
  sec.style.display=sec.style.display==='none'?'flex':'none';
}
function togglePlay(){
  animPlaying=!animPlaying;
  document.getElementById('playBtn').textContent=animPlaying?'⏹ Stop':'▶ Play';
  if(animPlaying){
    let fi=0;
    animInterval=setInterval(()=>{
      fi=(fi+1)%frames.length;
      const ac=document.getElementById('animCanvas');
      const acx=ac.getContext('2d');
      ac.width=gridSize;ac.height=gridSize;
      renderToCtx(acx,frames[fi].data,gridSize);
    },1000/fps);
  } else{clearInterval(animInterval);}
}
function setFPS(v){fps=Math.max(1,Math.min(24,parseInt(v)||4));}
function updateAnimPreview(){
  const ac=document.getElementById('animCanvas');
  const acx=ac.getContext('2d');
  ac.width=gridSize;ac.height=gridSize;
  renderToCtx(acx,frames[currentFrame].data,gridSize);
}

// ── EXPORT ──
function openExport(){
  updateExportPreview();
  document.getElementById('exportModal').classList.add('open');
}
function closeExport(){document.getElementById('exportModal').classList.remove('open');}
function closeModals(){document.querySelectorAll('.modal-bg').forEach(m=>m.classList.remove('open'));}
function setExportScale(s,el){
  exportScale=s;
  document.querySelectorAll('.export-size-btn').forEach(b=>b.classList.remove('active'));
  el.classList.add('active');
  updateExportPreview();
}
function updateExportPreview(){
  const c=document.getElementById('exportPreview');
  const sz=gridSize*exportScale;
  c.width=sz;c.height=sz;c.style.maxHeight='180px';
  const cx=c.getContext('2d');
  cx.imageSmoothingEnabled=false;
  renderToCtx(cx,frames[currentFrame].data,gridSize,exportScale);
}
function getExportCanvas(){
  const c=document.createElement('canvas');
  const sz=gridSize*exportScale;
  c.width=sz;c.height=sz;
  const cx=c.getContext('2d');cx.imageSmoothingEnabled=false;
  renderToCtx(cx,frames[currentFrame].data,gridSize,exportScale);
  return c;
}
function downloadPNG(){
  const c=getExportCanvas();
  const a=document.createElement('a');a.download='pixel-art.png';a.href=c.toDataURL('image/png');a.click();
  showToast('✅ Downloaded!');closeExport();
}
async function copyToClipboard(){
  const c=getExportCanvas();
  c.toBlob(async b=>{
    try{await navigator.clipboard.write([new ClipboardItem({'image/png':b})]);showToast('📋 Copied to clipboard!');}
    catch{showToast('❌ Copy failed — try Download');}
  });
  closeExport();
}

// ── KEYBOARD SHORTCUTS ──
function setupKeyboard(){
  document.addEventListener('keydown',e=>{
    if(e.target.tagName==='INPUT')return;
    const k=e.key.toLowerCase();
    if(k==='d')setTool('draw');
    if(k==='e')setTool('erase');
    if(k==='f')setTool('fill');
    if(k==='i')setTool('eyedrop');
    if(k==='l')setTool('line');
    if(k==='r')setTool('rect');
    if(k==='c')setTool('circle');
    if((e.ctrlKey||e.metaKey)&&k==='z'){e.preventDefault();e.shiftKey?redo():undo();}
    if((e.ctrlKey||e.metaKey)&&k==='y'){e.preventDefault();redo();}
    if(k==='=')setZoom(zoom+1);
    if(k==='-')setZoom(zoom-1);
    if(k==='[')brushSize=Math.max(1,brushSize-1);
    if(k===']')brushSize=Math.min(8,brushSize+1);
  });
}

// ── SPARKLE EFFECT ──
function spawnSparkle(cx,cy){
  if(Math.random()>.3)return;
  const emojis=['✨','⭐','💥','🌟','💫'];
  const el=document.createElement('div');
  el.className='sparkle';
  el.textContent=emojis[~~(Math.random()*emojis.length)];
  el.style.left=(cx+Math.random()*20-10)+'px';
  el.style.top=(cy+Math.random()*20-10)+'px';
  document.body.appendChild(el);
  setTimeout(()=>el.remove(),500);
}

// ── TOAST ──
function showToast(msg){
  const t=document.getElementById('toast');t.textContent=msg;t.classList.add('show');
  clearTimeout(t._to);t._to=setTimeout(()=>t.classList.remove('show'),2500);
}

// ── HINT ──
function hideHintAfterDelay(){
  mainCanvas.addEventListener('mousedown',()=>{
    const h=document.getElementById('canvasHint');
    h.style.opacity='0';setTimeout(()=>h.style.display='none',400);
  },{once:true});
}

// ── START ──
init();
</script>
</body>
</html>
