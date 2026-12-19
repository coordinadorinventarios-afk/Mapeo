<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>MapeoWMS v5.5 — Mapeo de Bodega</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script src="https://unpkg.com/html5-qrcode@2.3.8/html5-qrcode.min.js"></script>
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap');
    body {
      font-family: 'Inter', sans-serif;
      background-color: #f1f5f9;
      -webkit-tap-highlight-color: transparent;
    }
    .tab-active {
      color: #1d4ed8;
      border-bottom: 3px solid #1d4ed8;
      font-weight: 700;
    }
    .mode-btn-active-in {
      background-color: #059669;
      color: white;
      border-color: #059669;
    }
    .mode-btn-active-out {
      background-color: #e11d48;
      color: white;
      border-color: #e11d48;
    }
    .mode-btn-active-mov {
      background-color: #2563eb;
      color: white;
      border-color: #2563eb;
    }
    input, select, textarea {
      font-size: 16px !important;
    }
    #reader video {
      border-radius: 0.75rem;
      object-fit: cover;
    }
  </style>
</head>
<body class="pb-20 text-slate-800">

  <!-- Barra Superior -->
  <header class="bg-slate-900 text-white sticky top-0 z-30 shadow-md">
    <div class="max-w-2xl mx-auto px-4 py-3 flex items-center justify-between gap-2">
      <div class="flex items-center gap-2.5 min-w-0">
        <div class="bg-blue-600 p-2 rounded-xl shadow-inner shrink-0">
          <svg class="w-6 h-6 text-white" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M20 7l-8-4-8 4m16 0l-8 4m8-4v10l-8 4m0-10L4 7m8 4v10M4 7v10l8 4"/>
          </svg>
        </div>
        <div class="min-w-0">
          <div class="flex items-center gap-1.5 flex-wrap">
            <h1 class="font-extrabold text-lg leading-tight tracking-tight">MapeoWMS</h1>
            <span class="bg-blue-500/30 text-blue-200 border border-blue-400/40 text-[10px] font-bold px-1.5 py-0.5 rounded">v5.5</span>
            <span id="pendingQueueBadge" class="text-[10px] font-bold px-2 py-0.5 rounded-full bg-emerald-500/20 text-emerald-200 border border-emerald-400/40">Al día</span>
          </div>
          <div class="flex items-center gap-1.5">
            <span id="cloudDot" class="w-2 h-2 rounded-full bg-amber-400"></span>
            <p id="cloudStatusText" class="text-[11px] text-slate-300 font-medium truncate">Modo Local (Sin Sheets)</p>
          </div>
        </div>
      </div>

      <div class="flex items-center gap-2 shrink-0">
        <button id="btnSyncNow" onclick="syncFromCloud()" title="Sincronizar con Google Sheets" class="hidden bg-emerald-600 hover:bg-emerald-500 active:scale-95 text-white px-2.5 py-2 rounded-xl text-xs font-bold flex items-center gap-1 transition">
          <svg id="syncIcon" class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15"/>
          </svg>
          <span>Sync</span>
        </button>

        <button onclick="openSettingsModal()" title="Configuración y Google Sheets" class="bg-slate-800 hover:bg-slate-700 active:scale-95 p-2 rounded-xl text-slate-200 transition border border-slate-700">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.826 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.826 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065c-.426 1.756-2.924 1.756-3.35 0a1.724 1.724 0 00-2.573-1.066c-1.543.94-3.31-.826-2.37-2.37a1.724 1.724 0 00-1.065-2.572c-1.756-.426-1.756-2.924 0-3.35a1.724 1.724 0 001.066-2.573c-.94-1.543.826-3.31 2.37-2.37.996.608 2.296.07 2.572-1.065z"/>
            <path stroke-linecap="round" stroke-linejoin="round" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"/>
          </svg>
        </button>
      </div>
    </div>

    <!-- Navegación Principal (5 Pestañas) -->
    <nav class="bg-white text-slate-600 border-b border-slate-200 overflow-x-auto">
      <div class="max-w-2xl mx-auto grid grid-cols-5 text-center text-[11px] sm:text-sm font-medium">
        <button onclick="switchTab('operar')" id="tab-operar" class="py-3 tab-active transition">Operar</button>
        <button onclick="switchTab('ubicaciones')" id="tab-ubicaciones" class="py-3 transition">Ubicaciones</button>
        <button onclick="switchTab('inventario')" id="tab-inventario" class="py-3 transition">Inventario</button>
        <button onclick="switchTab('kardex')" id="tab-kardex" class="py-3 transition">Kardex</button>
        <button onclick="switchTab('catalogo')" id="tab-catalogo" class="py-3 transition">Catálogo</button>
      </div>
    </nav>
  </header>

  <!-- Contenedor Principal -->
  <main class="max-w-2xl mx-auto p-3 sm:p-4 space-y-4">

    <!-- ==================== PESTAÑA 1: OPERAR ==================== -->
    <section id="view-operar" class="space-y-4">
      <div class="bg-white p-2 rounded-2xl shadow-sm border border-slate-200 grid grid-cols-3 gap-1.5">
        <button type="button" onclick="setMode('ENTRADA')" id="btnMode-ENTRADA" class="mode-btn-active-in py-2.5 px-2 rounded-xl font-bold text-xs sm:text-sm border border-slate-200 flex items-center justify-center gap-1.5 transition">
          <span>+ Entrada</span>
        </button>
        <button type="button" onclick="setMode('SALIDA')" id="btnMode-SALIDA" class="bg-slate-50 text-slate-600 py-2.5 px-2 rounded-xl font-bold text-xs sm:text-sm border border-slate-200 flex items-center justify-center gap-1.5 transition">
          <span>- Salida</span>
        </button>
        <button type="button" onclick="setMode('TRASLADO')" id="btnMode-TRASLADO" class="bg-slate-50 text-slate-600 py-2.5 px-2 rounded-xl font-bold text-xs sm:text-sm border border-slate-200 flex items-center justify-center gap-1.5 transition">
          <span>⇄ Traslado</span>
        </button>
      </div>

      <form id="opForm" onsubmit="handleOperationSubmit(event)" class="bg-white p-4 rounded-2xl shadow-sm border border-slate-200 space-y-4">
        <div class="flex items-center justify-between bg-slate-50 px-3 py-2 rounded-xl border border-slate-200 text-xs">
          <span class="text-slate-500 font-medium">Operario: <strong id="displayOperator" class="text-slate-800">Sin asignar</strong></span>
          <button type="button" onclick="openSettingsModal()" class="text-blue-600 font-semibold hover:underline">Cambiar</button>
        </div>

        <div>
          <div class="flex items-center justify-between mb-1">
            <label id="lblUbi1" class="block text-xs font-bold uppercase tracking-wider text-slate-600">Ubicación Destino *</label>
            <button type="button" onclick="toggleLock('ubi1')" id="lockBtn-ubi1" class="text-xs font-semibold px-2 py-0.5 rounded-md bg-slate-100 text-slate-600 flex items-center gap-1">
              <span id="lockIcon-ubi1">🔓</span> <span id="lockText-ubi1">Fijar</span>
            </button>
          </div>
          <div class="flex gap-2">
            <input type="text" id="inputUbi1" list="locationsDatalist" required placeholder="2 letras Estantería (Ej: A01) • 3 letras Arrume (Ej: ARN1)" oninput="onLocation1Input()" class="w-full px-3.5 py-2.5 bg-slate-50 border border-slate-300 rounded-xl font-semibold text-slate-900 focus:ring-2 focus:ring-blue-500 focus:border-blue-500 outline-none" />
            <button type="button" onclick="startScanner('inputUbi1')" class="bg-slate-800 hover:bg-slate-700 active:scale-95 text-white px-3.5 rounded-xl flex items-center justify-center shrink-0" title="Escanear QR Ubicación">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M12 4v1m6 11h2m-6 0h-2v4m0-11v3m0 0h.01M12 12h4.01M16 20h4M4 12h4m12 0h.01M5 8h2a1 1 0 001-1V5a1 1 0 00-1-1H5a1 1 0 00-1 1v2a1 1 0 001 1zm12 0h2a1 1 0 001-1V5a1 1 0 00-1-1h-2a1 1 0 00-1 1v2a1 1 0 001 1zM5 20h2a1 1 0 001-1v-2a1 1 0 00-1-1H5a1 1 0 00-1 1v2a1 1 0 001 1z"/>
              </svg>
            </button>
          </div>
          <p id="ubi1AutoHint" class="text-[11px] text-slate-500 mt-1">Auto-detección: 2 letras = Estantería (100% base) • 3 letras = Arrume negro (sobreocupación)</p>
          <datalist id="locationsDatalist"></datalist>
        </div>

        <div id="divUbi2" class="hidden pt-1 border-t border-dashed border-slate-200">
          <div class="flex items-center justify-between mb-1">
            <label class="block text-xs font-bold uppercase tracking-wider text-blue-700">Ubicación Destino (Hacia dónde va) *</label>
            <button type="button" onclick="toggleLock('ubi2')" id="lockBtn-ubi2" class="text-xs font-semibold px-2 py-0.5 rounded-md bg-slate-100 text-slate-600 flex items-center gap-1">
              <span id="lockIcon-ubi2">🔓</span> <span id="lockText-ubi2">Fijar</span>
            </button>
          </div>
          <div class="flex gap-2">
            <input type="text" id="inputUbi2" list="locationsDatalist" placeholder="Ej: B01, ARN2..." class="w-full px-3.5 py-2.5 bg-blue-50/50 border border-blue-300 rounded-xl font-semibold text-slate-900 focus:ring-2 focus:ring-blue-500 focus:border-blue-500 outline-none" />
            <button type="button" onclick="startScanner('inputUbi2')" class="bg-blue-700 hover:bg-blue-600 active:scale-95 text-white px-3.5 rounded-xl flex items-center justify-center shrink-0" title="Escanear QR Destino">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M12 4v1m6 11h2m-6 0h-2v4m0-11v3m0 0h.01M12 12h4.01M16 20h4M4 12h4m12 0h.01M5 8h2a1 1 0 001-1V5a1 1 0 00-1-1H5a1 1 0 00-1 1v2a1 1 0 001 1zm12 0h2a1 1 0 001-1V5a1 1 0 00-1-1h-2a1 1 0 00-1 1v2a1 1 0 001 1zM5 20h2a1 1 0 001-1v-2a1 1 0 00-1-1H5a1 1 0 00-1 1v2a1 1 0 001 1z"/>
              </svg>
            </button>
          </div>
        </div>

        <div>
          <div class="flex items-center justify-between mb-1">
            <label class="block text-xs font-bold uppercase tracking-wider text-slate-600">Referencia *</label>
            <span id="catalogBadge" class="text-[11px] font-semibold text-slate-400">Escanea o escribe</span>
          </div>
          <div class="flex gap-2">
            <input type="text" id="inputRef" required placeholder="Ej: PUMNM037080" oninput="onReferenceInput()" onkeydown="handleRefKeydown(event)" class="w-full px-3.5 py-2.5 bg-slate-50 border border-slate-300 rounded-xl font-semibold text-slate-900 focus:ring-2 focus:ring-blue-500 focus:border-blue-500 outline-none" />
            <button type="button" onclick="startScanner('inputRef')" class="bg-blue-600 hover:bg-blue-500 active:scale-95 text-white px-3.5 rounded-xl flex items-center justify-center shrink-0" title="Escanear Código">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M3 9a2 2 0 012-2h.93a2 2 0 001.664-.89l.812-1.22A2 2 0 0110.07 4h3.86a2 2 0 011.664.89l.812 1.22A2 2 0 0018.07 7H19a2 2 0 012 2v9a2 2 0 01-2 2H5a2 2 0 01-2-2V9z"/>
                <path stroke-linecap="round" stroke-linejoin="round" d="M15 13a3 3 0 11-6 0 3 3 0 016 0z"/>
              </svg>
            </button>
          </div>
        </div>

        <div id="variantSelectorBox" class="hidden bg-indigo-50 border border-indigo-200 rounded-xl p-3 space-y-2">
          <p class="text-xs font-bold text-indigo-900">Variantes registradas para esta referencia (toca una):</p>
          <div id="variantButtons" class="flex flex-wrap gap-1.5"></div>
        </div>

        <div>
          <label class="block text-xs font-bold uppercase tracking-wider text-slate-600 mb-1">Desc. item *</label>
          <input type="text" id="inputDesc" required placeholder="Ej: PUERTA MEL NOVOPAN MULTIANCHO ENCHA 80cm" class="w-full px-3.5 py-2.5 bg-slate-50 border border-slate-300 rounded-xl text-slate-900 focus:ring-2 focus:ring-blue-500 focus:border-blue-500 outline-none" />
        </div>

        <div class="bg-slate-50 p-3 rounded-xl border border-slate-200 space-y-3">
          <p class="text-[11px] font-bold uppercase tracking-wider text-slate-500">Atributos de Variante (Registro Único)</p>
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            <div>
              <label class="block text-xs font-bold text-slate-700 mb-1">Desc. detalle ext. 1</label>
              <input type="text" id="inputExt1" list="ext1List" placeholder="Ej: POSITANO, FRESNO..." oninput="updateAvailableStockHint()" class="w-full px-3 py-2 bg-white border border-slate-300 rounded-xl text-slate-900 font-medium focus:ring-2 focus:ring-blue-500 outline-none" />
              <datalist id="ext1List"></datalist>
            </div>
            <div>
              <label class="block text-xs font-bold text-slate-700 mb-1">Detalle ext. 2</label>
              <input type="text" id="inputExt2" list="ext2List" placeholder="Ej: SUP, INF..." oninput="updateAvailableStockHint()" class="w-full px-3 py-2 bg-white border border-slate-300 rounded-xl text-slate-900 font-medium focus:ring-2 focus:ring-blue-500 outline-none" />
              <datalist id="ext2List"></datalist>
            </div>
          </div>
          <div>
            <label class="block text-xs font-bold text-slate-700 mb-1">Desc. ubicación</label>
            <input type="text" id="inputDescUbi" list="descUbiList" placeholder="Ej: PUERTAS DE STOCK" oninput="updateAvailableStockHint()" class="w-full px-3 py-2 bg-white border border-slate-300 rounded-xl text-slate-900 font-medium focus:ring-2 focus:ring-blue-500 outline-none" />
            <datalist id="descUbiList"></datalist>
          </div>
        </div>

        <div id="stockAlertBox" class="hidden bg-amber-50 border border-amber-200 rounded-xl p-3 flex items-center justify-between">
          <div>
            <p class="text-xs text-amber-800 font-semibold">Saldo exacto en <span id="stockAlertUbi" class="underline"></span>:</p>
            <p class="text-lg font-extrabold text-amber-950"><span id="stockAlertQty">0</span> unidades</p>
          </div>
          <button type="button" onclick="useAllStock()" class="bg-amber-600 hover:bg-amber-500 text-white text-xs font-bold px-3 py-2 rounded-lg shadow-sm active:scale-95">
            Usar Todo
          </button>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
          <div>
            <label class="block text-xs font-bold uppercase tracking-wider text-slate-600 mb-1">Categoría</label>
            <input type="text" id="inputCat" list="catList" placeholder="Ej: Stock, Ferretería..." class="w-full px-3.5 py-2.5 bg-slate-50 border border-slate-300 rounded-xl text-slate-900 focus:ring-2 focus:ring-blue-500 focus:border-blue-500 outline-none" />
            <datalist id="catList"></datalist>
          </div>

          <div>
            <label class="block text-xs font-bold uppercase tracking-wider text-slate-600 mb-1">Cantidad *</label>
            <div class="flex items-center gap-1.5">
              <button type="button" onclick="adjustQty(-1)" class="w-11 h-11 rounded-xl bg-slate-200 hover:bg-slate-300 font-extrabold text-lg text-slate-700 active:scale-95">-1</button>
              <input type="number" id="inputQty" required min="0.01" step="any" value="1" class="w-full text-center py-2.5 bg-slate-50 border border-slate-300 rounded-xl font-extrabold text-lg text-slate-900 focus:ring-2 focus:ring-blue-500 outline-none" />
              <button type="button" onclick="adjustQty(1)" class="w-11 h-11 rounded-xl bg-slate-200 hover:bg-slate-300 font-extrabold text-lg text-slate-700 active:scale-95">+1</button>
            </div>
            <div class="grid grid-cols-3 gap-1.5 mt-1.5">
              <button type="button" onclick="adjustQty(5)" class="py-1 rounded-lg bg-slate-100 hover:bg-slate-200 text-xs font-bold text-slate-700">+5</button>
              <button type="button" onclick="adjustQty(10)" class="py-1 rounded-lg bg-slate-100 hover:bg-slate-200 text-xs font-bold text-slate-700">+10</button>
              <button type="button" onclick="adjustQty(50)" class="py-1 rounded-lg bg-slate-100 hover:bg-slate-200 text-xs font-bold text-slate-700">+50</button>
            </div>
          </div>
        </div>

        <button type="submit" id="btnSubmitOp" class="w-full py-3.5 rounded-xl bg-emerald-600 hover:bg-emerald-500 active:scale-[0.99] text-white font-extrabold text-base shadow-md transition flex items-center justify-center gap-2">
          <span>+ Registrar Entrada</span>
        </button>
      </form>

      <div id="locationContentsPanel" class="hidden bg-white rounded-2xl shadow-sm border border-slate-200 overflow-hidden">
        <div class="bg-slate-800 text-white px-4 py-2.5 flex items-center justify-between gap-2">
          <div class="flex items-center gap-2 min-w-0">
            <span class="text-amber-400">📦</span>
            <h3 class="font-bold text-xs sm:text-sm truncate">Ubicación: <span id="locPanelTitle" class="text-amber-300 font-extrabold"></span></h3>
            <span id="locPanelStorageBadge" class="text-[10px] bg-blue-500/30 text-blue-200 border border-blue-400/40 px-2 py-0.5 rounded-full font-bold shrink-0">Estantería</span>
          </div>
          <span id="locPanelBadge" class="text-[11px] bg-slate-700 px-2.5 py-0.5 rounded-full font-bold shrink-0">0 ítems</span>
        </div>
        <div id="locPanelList" class="divide-y divide-slate-100"></div>
      </div>
    </section>

    <!-- ==================== PESTAÑA 2: UBICACIONES ==================== -->
    <section id="view-ubicaciones" class="hidden space-y-3">
      <div class="bg-white p-4 rounded-2xl shadow-sm border border-slate-200 space-y-3">
        <div class="flex items-center justify-between gap-2">
          <div>
            <h2 class="font-extrabold text-sm sm:text-base text-slate-900">Informe de Ocupación de Bodega</h2>
            <p class="text-xs text-slate-500">Estantería (2 letras) = 100% base • Arrume negro (3 letras) = sobreocupación (solo con stock)</p>
          </div>
          <button onclick="exportLocationsCSV()" class="bg-slate-800 hover:bg-slate-700 text-white text-xs font-bold px-3 py-2 rounded-xl shrink-0">
            Exportar Informe
          </button>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-3 gap-2">
          <div class="bg-blue-50/80 p-3 rounded-xl border border-blue-200 space-y-1">
            <p class="text-[10px] text-blue-800 font-extrabold uppercase">1. Ocupación Estantería (Base 100%)</p>
            <p id="kpiShelfOccPct" class="text-lg font-extrabold text-blue-950">0%</p>
            <p id="kpiShelfOccDetail" class="text-[11px] text-blue-700 font-semibold">0 de 0 estanterías</p>
            <div class="w-full h-2 bg-blue-200/80 rounded-full overflow-hidden mt-1">
              <div id="shelfProgressBar" class="h-full bg-blue-600 rounded-full transition-all duration-300" style="width: 0%"></div>
            </div>
          </div>

          <div class="bg-rose-50/80 p-3 rounded-xl border border-rose-200 space-y-1">
            <p class="text-[10px] text-rose-800 font-extrabold uppercase">2. Exceso / Sobreocupación</p>
            <p id="kpiExcessPct" class="text-lg font-extrabold text-rose-950">0%</p>
            <p id="kpiExcessDetail" class="text-[11px] text-rose-700 font-semibold">0 arrumes negros (0 unid.)</p>
            <p class="text-[10px] text-rose-600/90">Arrume negro vs. base estantería</p>
          </div>

          <div class="bg-emerald-50/80 p-3 rounded-xl border border-emerald-200 space-y-1">
            <p class="text-[10px] text-emerald-800 font-extrabold uppercase">3. Ocupación Total (Estant. + Arrume)</p>
            <p id="kpiCombinedPct" class="text-lg font-extrabold text-emerald-950">0%</p>
            <p id="kpiCombinedDetail" class="text-[11px] text-emerald-700 font-semibold">0 ocup. de 0 ubic. totales</p>
            <div class="w-full h-2 bg-emerald-200/80 rounded-full overflow-hidden mt-1">
              <div id="combinedProgressBar" class="h-full bg-emerald-600 rounded-full transition-all duration-300" style="width: 0%"></div>
            </div>
          </div>
        </div>

        <div class="bg-slate-50 p-3 rounded-xl border border-slate-200 space-y-3">
          <div class="space-y-1.5">
            <div class="flex items-center justify-between">
              <p class="text-[11px] font-extrabold uppercase tracking-wider text-slate-700">% Ocupación por Categoría en Estantería (toca para filtrar)</p>
              <button type="button" id="btnClearCatFilter" onclick="setLocCategoryFilter('ALL')" class="hidden text-[11px] font-bold text-blue-600 hover:underline">Ver todas</button>
            </div>
            <div id="shelfCategoryBreakdownList" class="grid grid-cols-1 sm:grid-cols-2 gap-1.5"></div>
          </div>

          <div class="pt-2.5 border-t border-slate-200 space-y-1.5">
            <div class="flex items-center justify-between">
              <p class="text-[11px] font-extrabold uppercase tracking-wider text-slate-700">Filtrar por Tipo de Ubicación</p>
              <button type="button" id="btnClearTypeFilter" onclick="setLocTypeFilter('ALL')" class="hidden text-[11px] font-bold text-blue-600 hover:underline">Ver todos</button>
            </div>
            <div class="grid grid-cols-2 gap-1.5">
              <button type="button" id="typeCard-Estantería" onclick="setLocTypeFilter('Estantería')" class="flex items-center justify-between px-3 py-2 rounded-xl border bg-white border-slate-200 text-slate-800 hover:bg-blue-50/60 text-left transition">
                <div>
                  <p class="text-xs font-extrabold">🗄️ Estantería (2 letras • Base 100%)</p>
                  <p id="typePct-Estantería" class="text-[10px] text-slate-500 font-medium">0 ocupadas • 0 vacías</p>
                </div>
                <span id="typeCount-Estantería" class="text-xs font-extrabold px-2 py-0.5 rounded-lg bg-slate-100 text-slate-800">0 ubic.</span>
              </button>
              <button type="button" id="typeCard-Arrume negro" onclick="setLocTypeFilter('Arrume negro')" class="flex items-center justify-between px-3 py-2 rounded-xl border bg-white border-slate-200 text-slate-800 hover:bg-blue-50/60 text-left transition">
                <div>
                  <p class="text-xs font-extrabold">⬛ Arrume negro (3 letras • Exceso)</p>
                  <p id="typePct-Arrume negro" class="text-[10px] text-slate-500 font-medium">0% exceso sobre base</p>
                </div>
                <span id="typeCount-Arrume negro" class="text-xs font-extrabold px-2 py-0.5 rounded-lg bg-slate-100 text-slate-800">0 ubic.</span>
              </button>
            </div>
          </div>
        </div>

        <form onsubmit="handleCreateLocation(event)" class="bg-blue-50/70 border border-blue-200 rounded-xl p-3 space-y-2.5">
          <p class="text-xs font-extrabold text-blue-950">+ Crear o Configurar Ubicación en Mapa</p>
          <div class="grid grid-cols-1 sm:grid-cols-3 gap-2">
            <div class="flex gap-1.5 sm:col-span-1">
              <input type="text" id="newLocCode" required placeholder="Ej: A01 (2 letras) o ARN1 (3 letras)" oninput="onNewLocCodeInput()" class="w-full px-3 py-2 bg-white border border-blue-300 rounded-xl text-sm font-bold text-slate-900 outline-none focus:ring-2 focus:ring-blue-500" />
              <button type="button" onclick="startScanner('newLocCode')" class="bg-blue-700 text-white px-2.5 rounded-xl shrink-0" title="Escanear QR Ubicación">
                <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M12 4v1m6 11h2m-6 0h-2v4m0-11v3m0 0h.01M12 12h4.01M16 20h4M4 12h4m12 0h.01M5 8h2a1 1 0 001-1V5a1 1 0 00-1-1H5a1 1 0 00-1 1v2a1 1 0 001 1zm12 0h2a1 1 0 001-1V5a1 1 0 00-1-1h-2a1 1 0 00-1 1v2a1 1 0 001 1zM5 20h2a1 1 0 001-1v-2a1 1 0 00-1-1H5a1 1 0 00-1 1v2a1 1 0 001 1z"/>
                </svg>
              </button>
            </div>
            <select id="newLocType" class="w-full px-3 py-2 bg-white border border-blue-300 rounded-xl text-sm font-bold text-slate-900 outline-none focus:ring-2 focus:ring-blue-500">
              <option value="Estantería">🗄️ Estantería</option>
              <option value="Arrume negro">⬛ Arrume negro</option>
            </select>
            <input type="text" id="newLocDesc" placeholder="Zona / Pasillo (opcional)" class="w-full px-3 py-2 bg-white border border-blue-300 rounded-xl text-sm text-slate-900 outline-none focus:ring-2 focus:ring-blue-500" />
          </div>
          <p id="newLocAutoNote" class="text-[11px] text-blue-800">2 letras = Estantería (100% base) • 3 letras = Arrume negro (sobreocupación, solo con stock).</p>
          <button type="submit" class="w-full py-2 bg-blue-600 hover:bg-blue-500 active:scale-[0.99] text-white font-bold text-xs sm:text-sm rounded-xl shadow-sm transition">
            Guardar Ubicación en Mapa
          </button>
        </form>

        <div class="space-y-2 pt-1">
          <div class="flex gap-1.5 text-xs font-bold">
            <button onclick="setLocFilter('ALL')" id="locFilter-ALL" class="flex-1 py-1.5 rounded-lg bg-slate-800 text-white">Todas</button>
            <button onclick="setLocFilter('OCCUPIED')" id="locFilter-OCCUPIED" class="flex-1 py-1.5 rounded-lg bg-slate-100 text-slate-600">Con Mercancía</button>
            <button onclick="setLocFilter('EMPTY')" id="locFilter-EMPTY" class="flex-1 py-1.5 rounded-lg bg-slate-100 text-slate-600">Vacías</button>
          </div>
          <input type="text" id="searchLocMap" oninput="renderLocationsMap()" placeholder="Buscar ubicación, tipo, zona o categoría..." class="w-full px-3.5 py-2 bg-slate-50 border border-slate-300 rounded-xl text-sm outline-none focus:ring-2 focus:ring-blue-500" />
        </div>
      </div>

      <div id="locationsMapList" class="space-y-2.5"></div>
    </section>

    <!-- ==================== PESTAÑA 3: INVENTARIO ==================== -->
    <section id="view-inventario" class="hidden space-y-3">
      <div class="bg-white p-3.5 rounded-2xl shadow-sm border border-slate-200 space-y-3">
        <div class="flex flex-wrap items-center justify-between gap-2">
          <div class="flex bg-slate-100 p-1 rounded-xl text-xs font-bold">
            <button onclick="setInvGroup('ubicacion')" id="invGroup-ubicacion" class="px-3 py-1.5 rounded-lg bg-white text-blue-700 shadow-sm">Por Ubicación</button>
            <button onclick="setInvGroup('producto')" id="invGroup-producto" class="px-3 py-1.5 rounded-lg text-slate-600">Por Variante</button>
          </div>
          <button onclick="exportInventoryCSV()" class="bg-emerald-600 hover:bg-emerald-500 text-white text-xs font-bold px-3 py-2 rounded-xl flex items-center gap-1.5 shadow-sm">
            <span>Exportar Excel</span>
          </button>
        </div>

        <input type="text" id="searchInv" oninput="renderInventory()" placeholder="Buscar ubicación, ref, ext. 1, ext. 2, desc. ubicación o categoría..." class="w-full px-3.5 py-2 bg-slate-50 border border-slate-300 rounded-xl text-sm outline-none focus:ring-2 focus:ring-blue-500" />
        
        <div class="grid grid-cols-3 gap-2 text-center pt-1">
          <div class="bg-slate-50 p-2 rounded-xl border border-slate-100">
            <p class="text-[11px] text-slate-500 font-medium">Ubicaciones</p>
            <p id="statLocations" class="text-base font-extrabold text-slate-800">0</p>
          </div>
          <div class="bg-slate-50 p-2 rounded-xl border border-slate-100">
            <p class="text-[11px] text-slate-500 font-medium">Registros Únicos</p>
            <p id="statSkus" class="text-base font-extrabold text-slate-800">0</p>
          </div>
          <div class="bg-blue-50 p-2 rounded-xl border border-blue-100">
            <p class="text-[11px] text-blue-600 font-medium">Unidades Totales</p>
            <p id="statUnits" class="text-base font-extrabold text-blue-800">0</p>
          </div>
        </div>
      </div>

      <div id="inventoryList" class="space-y-2.5"></div>
    </section>

    <!-- ==================== PESTAÑA 4: KARDEX ==================== -->
    <section id="view-kardex" class="hidden space-y-3">
      <div class="bg-white p-3.5 rounded-2xl shadow-sm border border-slate-200 space-y-3">
        <div class="flex items-center justify-between">
          <h2 class="font-bold text-slate-800 text-sm">Historial de Movimientos</h2>
          <button onclick="exportKardexCSV()" class="bg-slate-800 hover:bg-slate-700 text-white text-xs font-bold px-3 py-2 rounded-xl">
            Exportar Kardex
          </button>
        </div>
        <div class="flex gap-1.5 overflow-x-auto pb-1 text-xs font-bold">
          <button onclick="setKardexFilter('ALL')" id="kFilter-ALL" class="px-3 py-1.5 rounded-lg bg-blue-600 text-white">Todos</button>
          <button onclick="setKardexFilter('ENTRADA')" id="kFilter-ENTRADA" class="px-3 py-1.5 rounded-lg bg-slate-100 text-slate-600">Entradas</button>
          <button onclick="setKardexFilter('SALIDA')" id="kFilter-SALIDA" class="px-3 py-1.5 rounded-lg bg-slate-100 text-slate-600">Salidas</button>
          <button onclick="setKardexFilter('TRASLADO')" id="kFilter-TRASLADO" class="px-3 py-1.5 rounded-lg bg-slate-100 text-slate-600">Traslados</button>
        </div>
      </div>

      <div id="kardexList" class="space-y-2"></div>
    </section>

    <!-- ==================== PESTAÑA 5: CATÁLOGO ==================== -->
    <section id="view-catalogo" class="hidden space-y-3">
      <div class="bg-white p-4 rounded-2xl shadow-sm border border-slate-200 space-y-3">
        <div class="flex items-center justify-between">
          <div>
            <h2 class="font-bold text-slate-800 text-sm">Catálogo de Variantes (<span id="catCount">0</span>)</h2>
            <p class="text-xs text-slate-500">Autocompleta item, extensiones, desc. ubicación y categoría</p>
          </div>
          <button onclick="exportCatalogCSV()" class="bg-slate-800 text-white text-xs font-bold px-3 py-2 rounded-xl">Exportar</button>
        </div>

        <div class="bg-blue-50 border border-blue-200 rounded-xl p-3 space-y-2">
          <p class="text-xs text-blue-900 font-semibold">Importar catálogo desde CSV (Excel):</p>
          <p class="text-[11px] text-blue-700 leading-tight">Columnas: <code>Referencia,Desc. item,Desc. detalle ext. 1,Detalle ext. 2,Desc. ubicación,Categoria</code></p>
          <input type="file" id="csvCatalogInput" accept=".csv" onchange="importCatalogCSV(event)" class="block w-full text-xs text-slate-600 file:mr-3 file:py-1.5 file:px-3 file:rounded-lg file:border-0 file:text-xs file:font-bold file:bg-blue-600 file:text-white hover:file:bg-blue-500" />
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-3 gap-2 pt-1">
          <div>
            <label class="block text-[10px] font-extrabold uppercase tracking-wider text-slate-500 mb-1">1. Referencia / Descripción</label>
            <input type="text" id="searchCatRefDesc" oninput="renderCatalog()" placeholder="Ej: PUMNM037080 o puerta..." class="w-full px-3 py-2 bg-slate-50 border border-slate-300 rounded-xl text-xs sm:text-sm outline-none focus:ring-2 focus:ring-blue-500" />
          </div>
          <div>
            <label class="block text-[10px] font-extrabold uppercase tracking-wider text-slate-500 mb-1">2. Extensiones (Ext. 1 / 2)</label>
            <input type="text" id="searchCatExt" oninput="renderCatalog()" placeholder="Ej: POSITANO, SUP..." class="w-full px-3 py-2 bg-slate-50 border border-slate-300 rounded-xl text-xs sm:text-sm outline-none focus:ring-2 focus:ring-blue-500" />
          </div>
          <div>
            <label class="block text-[10px] font-extrabold uppercase tracking-wider text-slate-500 mb-1">3. Categoría</label>
            <select id="searchCatCategory" onchange="renderCatalog()" class="w-full px-3 py-2 bg-slate-50 border border-slate-300 rounded-xl text-xs sm:text-sm font-semibold text-slate-800 outline-none focus:ring-2 focus:ring-blue-500">
              <option value="ALL">Todas las categorías</option>
            </select>
          </div>
        </div>
        <div class="flex justify-end">
          <button type="button" onclick="clearCatalogFilters()" class="text-[11px] font-bold text-blue-600 hover:underline">Limpiar filtros</button>
        </div>
      </div>

      <div id="catalogList" class="space-y-2"></div>
    </section>

  </main>

  <!-- ==================== MODAL TRASLADO MASIVO DE UBICACIÓN ==================== -->
  <div id="moveAllModal" class="fixed inset-0 bg-slate-900/75 z-50 hidden flex items-center justify-center p-4">
    <div class="bg-white rounded-2xl max-w-md w-full p-5 space-y-4 shadow-2xl">
      <div class="flex items-center justify-between border-b border-slate-200 pb-3">
        <div>
          <h3 class="font-extrabold text-base text-slate-900">Mover Toda la Ubicación</h3>
          <p id="moveAllSubtitle" class="text-xs text-slate-500"></p>
        </div>
        <button onclick="closeMoveAllModal()" class="text-slate-400 hover:text-slate-700 font-bold text-lg">✕</button>
      </div>

      <div id="moveAllSummary" class="bg-slate-50 border border-slate-200 rounded-xl p-3 text-xs space-y-1 max-h-44 overflow-y-auto"></div>

      <div>
        <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Ubicación Destino *</label>
        <div class="flex gap-2">
          <input type="text" id="moveAllDestInput" list="locationsDatalist" placeholder="Ej: B01 o ARN2" class="w-full px-3.5 py-2.5 bg-slate-50 border border-slate-300 rounded-xl font-bold text-slate-900 outline-none focus:ring-2 focus:ring-blue-500" />
          <button type="button" onclick="startScanner('moveAllDestInput')" class="bg-blue-700 text-white px-3 rounded-xl shrink-0" title="Escanear QR Destino">QR</button>
        </div>
      </div>

      <div class="flex gap-2 pt-1">
        <button type="button" onclick="closeMoveAllModal()" class="flex-1 bg-slate-100 hover:bg-slate-200 text-slate-700 font-bold text-xs py-3 rounded-xl">Cancelar</button>
        <button type="button" onclick="confirmMoveAllLocation()" class="flex-1 bg-blue-600 hover:bg-blue-500 text-white font-extrabold text-xs py-3 rounded-xl shadow-sm">⇄ Mover Todo</button>
      </div>
    </div>
  </div>

  <!-- ==================== MODAL ESCÁNER CÁMARA ==================== -->
  <div id="scannerModal" class="fixed inset-0 bg-slate-900/90 z-50 hidden flex flex-col justify-center p-4">
    <div class="bg-white rounded-2xl max-w-md w-full mx-auto overflow-hidden shadow-2xl">
      <div class="p-3.5 bg-slate-900 text-white flex items-center justify-between">
        <span class="font-bold text-sm" id="scannerTitle">Escaneando código...</span>
        <button onclick="stopScanner()" class="bg-rose-600 text-white text-xs font-bold px-3 py-1.5 rounded-lg">Cerrar</button>
      </div>
      <div class="p-3 bg-black">
        <div id="reader" class="w-full overflow-hidden rounded-xl"></div>
      </div>
      <div class="p-3 text-center text-xs text-slate-500 bg-slate-50">
        Apunta la cámara al código QR o código de barras
      </div>
    </div>
  </div>

  <!-- ==================== MODAL CONFIGURACIÓN & GOOGLE SHEETS ==================== -->
  <div id="settingsModal" class="fixed inset-0 bg-slate-900/75 z-50 hidden flex items-center justify-center p-4 overflow-y-auto">
    <div class="bg-white rounded-2xl max-w-lg w-full p-5 space-y-4 shadow-2xl my-8">
      <div class="flex items-center justify-between border-b border-slate-200 pb-3">
        <h3 class="font-extrabold text-base text-slate-900">Configuración & Sincronización (v5.5)</h3>
        <button onclick="closeSettingsModal()" class="text-slate-400 hover:text-slate-700 font-bold text-lg">✕</button>
      </div>

      <div>
        <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Nombre del Operario / Dispositivo</label>
        <input type="text" id="inputOperatorName" placeholder="Ej: Celular Bodega 1" class="w-full px-3.5 py-2 bg-slate-50 border border-slate-300 rounded-xl text-sm font-semibold" />
      </div>

      <div>
        <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Tipo por Defecto (Si no tiene 2 ni 3 letras)</label>
        <select id="inputDefaultLocType" class="w-full px-3.5 py-2 bg-slate-50 border border-slate-300 rounded-xl text-sm font-bold text-slate-800">
          <option value="Estantería">🗄️ Estantería</option>
          <option value="Arrume negro">⬛ Arrume negro</option>
        </select>
      </div>

      <div class="bg-emerald-50 border border-emerald-200 rounded-xl p-3.5 space-y-2.5">
        <div class="flex items-center justify-between gap-2">
          <div class="flex items-center gap-2">
            <span class="bg-emerald-600 text-white text-[10px] font-extrabold px-2 py-0.5 rounded uppercase">Multiusuario</span>
            <h4 class="font-bold text-sm text-emerald-950">Conexión con Google Sheets</h4>
          </div>
          <button type="button" onclick="toggleAppsScriptHelp()" class="text-[11px] font-bold text-emerald-700 underline">Ver código Apps Script</button>
        </div>
        <p class="text-xs text-emerald-800 leading-relaxed">
          Pega aquí la URL de tu <strong>Aplicación Web de Google Apps Script</strong>. Los movimientos sin conexión quedan en cola y se reintentan automáticamente al volver el internet.
        </p>
        <input type="url" id="inputSheetsUrl" placeholder="https://script.google.com/macros/s/.../exec" class="w-full px-3 py-2 bg-white border border-emerald-300 rounded-xl text-xs font-mono text-slate-800" />
        <div class="flex gap-2">
          <button type="button" onclick="saveSettings()" class="flex-1 bg-emerald-600 hover:bg-emerald-500 text-white font-bold text-xs py-2.5 rounded-xl shadow-sm">
            Guardar y Conectar
          </button>
          <button type="button" onclick="testSheetsConnection()" class="bg-white border border-emerald-300 text-emerald-800 font-bold text-xs px-3 py-2.5 rounded-xl hover:bg-emerald-100">
            Probar Conexión
          </button>
        </div>

        <div id="appsScriptHelperBox" class="hidden pt-2 border-t border-emerald-200 space-y-2">
          <div class="flex items-center justify-between">
            <span class="text-[11px] font-extrabold text-emerald-950">Código para Google Sheets (con candado anti-duplicados):</span>
            <button type="button" onclick="copyAppsScriptCode()" class="bg-emerald-700 hover:bg-emerald-600 text-white text-[10px] font-bold px-2.5 py-1 rounded-lg">Copiar Script</button>
          </div>
          <textarea id="appsScriptCodeArea" readonly rows="7" class="w-full p-2 bg-slate-900 text-emerald-200 font-mono text-[10px] rounded-xl border border-slate-700"></textarea>
        </div>
      </div>

      <div class="border-t border-slate-200 pt-3 space-y-2">
        <p class="text-xs font-bold uppercase text-slate-500">Respaldo Local y Mantenimiento</p>
        <div class="grid grid-cols-2 gap-2">
          <button type="button" onclick="downloadBackupJSON()" class="bg-slate-100 hover:bg-slate-200 text-slate-800 font-bold text-xs py-2.5 rounded-xl">
            Descargar Copia (.JSON)
          </button>
          <label class="bg-slate-100 hover:bg-slate-200 text-slate-800 font-bold text-xs py-2.5 rounded-xl text-center cursor-pointer">
            Restaurar Copia
            <input type="file" accept=".json" onchange="restoreBackupJSON(event)" class="hidden" />
          </label>
        </div>
        <button type="button" onclick="clearAllLocalData()" class="w-full bg-rose-50 hover:bg-rose-100 text-rose-700 border border-rose-200 font-bold text-xs py-2 rounded-xl mt-2">
          Borrar Datos Locales (Iniciar en Cero)
        </button>
      </div>
    </div>
  </div>

  <!-- Toast de Notificación -->
  <div id="toast" class="fixed bottom-5 left-1/2 -translate-x-1/2 bg-slate-900 text-white px-4 py-2.5 rounded-xl shadow-xl text-xs font-bold z-50 hidden transition-opacity"></div>

  <script>
    const STORAGE_KEYS = {
      INVENTORY: 'mapeowms_inventory_v4',
      KARDEX: 'mapeowms_kardex_v4',
      CATALOG: 'mapeowms_catalog_v4',
      LOCATIONS: 'mapeowms_locations_v5',
      SETTINGS: 'mapeowms_settings_v2',
      PENDING_QUEUE: 'mapeowms_pending_queue_v55'
    };

    const STORAGE_TYPES = ['Estantería', 'Arrume negro'];

    const APPS_SCRIPT_TEMPLATE = `const SHEET_NAMES = {
  LOCATIONS: 'Ubicaciones',
  INVENTORY: 'Inventario',
  KARDEX: 'Kardex',
  CATALOG: 'Catalogo'
};

function getOrCreateSheet(ss, name, headers) {
  let sh = ss.getSheetByName(name);
  if (!sh) {
    sh = ss.insertSheet(name);
    sh.appendRow(headers);
  } else if (sh.getLastRow() === 0) {
    sh.appendRow(headers);
  }
  return sh;
}

function isDuplicateMovementId(karSh, movId) {
  if (!movId) return false;
  const lastRow = karSh.getLastRow();
  if (lastRow < 2) return false;
  const ids = karSh.getRange(2, 1, lastRow - 1, 1).getValues().flat();
  return ids.some(v => String(v || '').trim() === String(movId).trim());
}

function countLetters(val) {
  const matches = String(val || '').match(/[A-Za-zÁÉÍÓÚÜÑáéíóúüñ]/g);
  return matches ? matches.length : 0;
}

function resolveTipoUbicacion(code, rawTipo) {
  const letters = countLetters(code);
  if (letters === 2) return 'Estantería';
  if (letters === 3) return 'Arrume negro';
  const t = String(rawTipo || '').trim().toLowerCase();
  if (t.includes('arrume') || t.includes('negro')) return 'Arrume negro';
  return 'Estantería';
}

function doGet(e) {
  const ss = SpreadsheetApp.getActiveSpreadsheet();
  const locSh = getOrCreateSheet(ss, SHEET_NAMES.LOCATIONS, ['Ubicacion', 'Tipo_Ubicacion', 'Zona', 'Actualizado']);
  const invSh = getOrCreateSheet(ss, SHEET_NAMES.INVENTORY, ['Ubicacion', 'Tipo_Ubicacion', 'Referencia', 'Desc_Item', 'Ext_1', 'Ext_2', 'Desc_Ubicacion', 'Categoria', 'Cantidad']);
  const karSh = getOrCreateSheet(ss, SHEET_NAMES.KARDEX, ['ID', 'Fecha', 'Tipo', 'Origen', 'Tipo_Origen', 'Destino', 'Tipo_Destino', 'Referencia', 'Desc_Item', 'Ext_1', 'Ext_2', 'Desc_Ubicacion', 'Categoria', 'Cantidad', 'Operario']);
  const catSh = getOrCreateSheet(ss, SHEET_NAMES.CATALOG, ['Referencia', 'Desc_Item', 'Ext_1', 'Ext_2', 'Desc_Ubicacion', 'Categoria']);

  const locations = locSh.getDataRange().getValues().slice(1).filter(r => r[0]).map(r => ({
    ubi: String(r[0]),
    tipo: resolveTipoUbicacion(r[0], r[1]),
    zona: String(r[2] || '')
  }));

  const inventory = invSh.getDataRange().getValues().slice(1).filter(r => r[0] && Number(r[8]) > 0).map(r => ({
    ubi: String(r[0]),
    tipoUbi: resolveTipoUbicacion(r[0], r[1]),
    ref: String(r[2]),
    desc: String(r[3]),
    ext1: String(r[4] || ''),
    ext2: String(r[5] || ''),
    descUbi: String(r[6] || ''),
    cat: String(r[7] || 'General'),
    qty: Number(r[8])
  }));

  const kardex = karSh.getDataRange().getValues().slice(1).filter(r => r[0]).reverse().map(r => ({
    id: String(r[0]), fecha: String(r[1]), tipo: String(r[2]),
    origen: String(r[3]), tipoOrigen: String(r[4] || ''),
    destino: String(r[5]), tipoDestino: String(r[6] || ''),
    ref: String(r[7]), desc: String(r[8]), ext1: String(r[9] || ''),
    ext2: String(r[10] || ''), descUbi: String(r[11] || ''),
    cat: String(r[12] || 'General'), qty: Number(r[13]), operario: String(r[14] || '')
  }));

  const catalog = catSh.getDataRange().getValues().slice(1).filter(r => r[0]).map(r => ({
    ref: String(r[0]), desc: String(r[1] || ''), ext1: String(r[2] || ''),
    ext2: String(r[3] || ''), descUbi: String(r[4] || ''), cat: String(r[5] || 'General')
  }));

  return ContentService.createTextOutput(JSON.stringify({
    status: 'ok', locations, inventory, kardex, catalog
  })).setMimeType(ContentService.MimeType.JSON);
}

function doPost(e) {
  const lock = LockService.getScriptLock();
  lock.waitLock(15000);
  try {
    const ss = SpreadsheetApp.getActiveSpreadsheet();
    const payload = JSON.parse(e.postData.contents || '{}');
    const locSh = getOrCreateSheet(ss, SHEET_NAMES.LOCATIONS, ['Ubicacion', 'Tipo_Ubicacion', 'Zona', 'Actualizado']);
    const invSh = getOrCreateSheet(ss, SHEET_NAMES.INVENTORY, ['Ubicacion', 'Tipo_Ubicacion', 'Referencia', 'Desc_Item', 'Ext_1', 'Ext_2', 'Desc_Ubicacion', 'Categoria', 'Cantidad']);
    const karSh = getOrCreateSheet(ss, SHEET_NAMES.KARDEX, ['ID', 'Fecha', 'Tipo', 'Origen', 'Tipo_Origen', 'Destino', 'Tipo_Destino', 'Referencia', 'Desc_Item', 'Ext_1', 'Ext_2', 'Desc_Ubicacion', 'Categoria', 'Cantidad', 'Operario']);
    const catSh = getOrCreateSheet(ss, SHEET_NAMES.CATALOG, ['Referencia', 'Desc_Item', 'Ext_1', 'Ext_2', 'Desc_Ubicacion', 'Categoria']);

    function upsertLocRow(ubi, tipo, zona) {
      const cleanUbi = String(ubi || '').trim();
      if (!cleanUbi || cleanUbi === '-') return;
      const resolvedTipo = resolveTipoUbicacion(cleanUbi, tipo);
      const data = locSh.getDataRange().getValues();
      for (let i = 1; i < data.length; i++) {
        if (String(data[i][0]).trim().toLowerCase() === cleanUbi.toLowerCase()) {
          locSh.getRange(i + 1, 2).setValue(resolvedTipo);
          if (zona) locSh.getRange(i + 1, 3).setValue(zona);
          locSh.getRange(i + 1, 4).setValue(new Date());
          return;
        }
      }
      locSh.appendRow([cleanUbi, resolvedTipo, zona || '', new Date()]);
    }

    function applyInvDelta(ubi, ref, desc, ext1, ext2, descUbi, cat, delta) {
      const cleanUbi = String(ubi || '').trim();
      if (!cleanUbi || cleanUbi === '-') return;
      const tipoUbi = resolveTipoUbicacion(cleanUbi, '');
      const data = invSh.getDataRange().getValues();
      for (let i = 1; i < data.length; i++) {
        if (
          String(data[i][0]).trim() === cleanUbi &&
          String(data[i][2]).trim() === String(ref).trim() &&
          String(data[i][4] || '') === String(ext1 || '') &&
          String(data[i][5] || '') === String(ext2 || '') &&
          String(data[i][6] || '') === String(descUbi || '')
        ) {
          const nextQty = Number((Number(data[i][8] || 0) + Number(delta)).toFixed(4));
          if (nextQty <= 0) {
            invSh.deleteRow(i + 1);
          } else {
            invSh.getRange(i + 1, 2).setValue(tipoUbi);
            invSh.getRange(i + 1, 4).setValue(desc);
            invSh.getRange(i + 1, 8).setValue(cat || 'General');
            invSh.getRange(i + 1, 9).setValue(nextQty);
          }
          return;
        }
      }
      if (Number(delta) > 0) {
        invSh.appendRow([cleanUbi, tipoUbi, ref, desc, ext1 || '', ext2 || '', descUbi || '', cat || 'General', Number(delta)]);
      }
    }

    if (payload.action === 'upsertLocation' && payload.location) {
      upsertLocRow(payload.location.ubi, payload.location.tipo, payload.location.zona);
    } else if (payload.action === 'registerMovement' && payload.movement) {
      const m = payload.movement;
      if (isDuplicateMovementId(karSh, m.id)) {
        return ContentService.createTextOutput(JSON.stringify({ status: 'ok', duplicate: true })).setMimeType(ContentService.MimeType.JSON);
      }

      const tipoOrig = (m.origen && m.origen !== '-') ? resolveTipoUbicacion(m.origen, m.tipoOrigen) : '';
      const tipoDest = (m.destino && m.destino !== '-') ? resolveTipoUbicacion(m.destino, m.tipoDestino) : '';

      if (m.tipo === 'ENTRADA') {
        upsertLocRow(m.destino, tipoDest, '');
        applyInvDelta(m.destino, m.ref, m.desc, m.ext1, m.ext2, m.descUbi, m.cat, m.qty);
      } else if (m.tipo === 'SALIDA') {
        upsertLocRow(m.origen, tipoOrig, '');
        applyInvDelta(m.origen, m.ref, m.desc, m.ext1, m.ext2, m.descUbi, m.cat, -m.qty);
      } else if (m.tipo === 'TRASLADO') {
        upsertLocRow(m.origen, tipoOrig, '');
        upsertLocRow(m.destino, tipoDest, '');
        applyInvDelta(m.origen, m.ref, m.desc, m.ext1, m.ext2, m.descUbi, m.cat, -m.qty);
        applyInvDelta(m.destino, m.ref, m.desc, m.ext1, m.ext2, m.descUbi, m.cat, m.qty);
      }

      karSh.appendRow([
        m.id, m.fecha, m.tipo, m.origen, tipoOrig, m.destino, tipoDest,
        m.ref, m.desc, m.ext1 || '', m.ext2 || '', m.descUbi || '', m.cat || 'General', m.qty, m.operario || ''
      ]);

      const catData = catSh.getDataRange().getValues();
      let foundCat = false;
      for (let i = 1; i < catData.length; i++) {
        if (
          String(catData[i][0]).trim() === String(m.ref).trim() &&
          String(catData[i][2] || '') === String(m.ext1 || '') &&
          String(catData[i][3] || '') === String(m.ext2 || '') &&
          String(catData[i][4] || '') === String(m.descUbi || '')
        ) {
          catSh.getRange(i + 1, 2).setValue(m.desc);
          catSh.getRange(i + 1, 6).setValue(m.cat || 'General');
          foundCat = true;
          break;
        }
      }
      if (!foundCat) {
        catSh.appendRow([m.ref, m.desc, m.ext1 || '', m.ext2 || '', m.descUbi || '', m.cat || 'General']);
      }
    }

    return ContentService.createTextOutput(JSON.stringify({ status: 'ok' })).setMimeType(ContentService.MimeType.JSON);
  } finally {
    lock.releaseLock();
  }
}`;

    let currentMode = 'ENTRADA';
    let locks = { ubi1: false, ubi2: false };
    let invGroupBy = 'ubicacion';
    let kardexFilter = 'ALL';
    let locFilter = 'ALL';
    let locCategoryFilter = 'ALL';
    let locTypeFilter = 'ALL';
    let html5QrCode = null;
    let activeScanTarget = null;
    let isSyncingNow = false;
    let moveAllSourceUbi = '';

    const DEFAULT_CATALOG = [
      { ref: 'PUMNM037080', desc: 'PUERTA MEL NOVOPAN MULTIANCHO ENCHA 80cm', ext1: 'POSITANO', ext2: 'SUP', descUbi: 'PUERTAS DE STOCK', cat: 'Stock' },
      { ref: 'PUMNM037080', desc: 'PUERTA MEL NOVOPAN MULTIANCHO ENCHA 80cm', ext1: 'CARTAGENA', ext2: 'SUP', descUbi: 'PUERTAS DE STOCK', cat: 'Stock' },
      { ref: 'PUMNM037080', desc: 'PUERTA MEL NOVOPAN MULTIANCHO ENCHA 80cm', ext1: 'FRESNO', ext2: 'SUP', descUbi: 'PUERTAS DE STOCK', cat: 'Stock' }
    ];

    let inventory = JSON.parse(localStorage.getItem(STORAGE_KEYS.INVENTORY)) || [];
    let kardex = JSON.parse(localStorage.getItem(STORAGE_KEYS.KARDEX)) || [];
    let catalog = JSON.parse(localStorage.getItem(STORAGE_KEYS.CATALOG)) || DEFAULT_CATALOG;
    let locationsMaster = JSON.parse(localStorage.getItem(STORAGE_KEYS.LOCATIONS)) || [];
    let pendingQueue = JSON.parse(localStorage.getItem(STORAGE_KEYS.PENDING_QUEUE)) || [];
    let settings = JSON.parse(localStorage.getItem(STORAGE_KEYS.SETTINGS)) || {
      operator: 'Operario 1',
      defaultLocType: 'Estantería',
      sheetsUrl: ''
    };

    function getPendingMovementIds() {
      return new Set(
        pendingQueue
          .filter(item => item && item.action === 'registerMovement' && item.movement && item.movement.id)
          .map(item => String(item.movement.id))
      );
    }

    function savePendingQueue() {
      localStorage.setItem(STORAGE_KEYS.PENDING_QUEUE, JSON.stringify(pendingQueue));
      updatePendingQueueBadge();
    }

    function updatePendingQueueBadge() {
      const badge = document.getElementById('pendingQueueBadge');
      if (!badge) return;
      const count = pendingQueue.length;
      if (count > 0) {
        badge.textContent = `Pendientes: ${count}`;
        badge.className = 'text-[10px] font-bold px-2 py-0.5 rounded-full bg-amber-500/25 text-amber-200 border border-amber-400/50';
      } else {
        badge.textContent = 'Al día';
        badge.className = 'text-[10px] font-bold px-2 py-0.5 rounded-full bg-emerald-500/20 text-emerald-200 border border-emerald-400/40';
      }
    }

    function enqueueTask(task) {
      if (task.action === 'registerMovement' && task.movement && task.movement.id) {
        if (pendingQueue.some(q => q.action === 'registerMovement' && q.movement?.id === task.movement.id)) {
          return;
        }
      }
      pendingQueue.push({ ...task, attempts: task.attempts || 0 });
      savePendingQueue();
    }

    function countLetters(val) {
      const matches = String(val || '').match(/[A-Za-zÁÉÍÓÚÜÑáéíóúüñ]/g);
      return matches ? matches.length : 0;
    }

    function normalizeStorageType(val, ubiCode = '') {
      const letters = countLetters(ubiCode);
      if (letters === 2) return 'Estantería';
      if (letters === 3) return 'Arrume negro';
      const clean = String(val || '').trim().toLowerCase();
      if (clean.includes('arrume') || clean.includes('negro')) return 'Arrume negro';
      if (clean.includes('estant')) return 'Estantería';
      return STORAGE_TYPES.includes(settings.defaultLocType) ? settings.defaultLocType : 'Estantería';
    }

    function getStockForUbi(ubiCode) {
      const target = String(ubiCode || '').trim().toLowerCase();
      return inventory
        .filter(i => (i.ubi || '').trim().toLowerCase() === target && Number(i.qty) > 0)
        .reduce((s, x) => s + Number(x.qty), 0);
    }

    window.addEventListener('DOMContentLoaded', () => {
      settings.defaultLocType = normalizeStorageType(settings.defaultLocType);
      document.getElementById('displayOperator').textContent = settings.operator || 'Sin asignar';
      document.getElementById('inputOperatorName').value = settings.operator || '';
      document.getElementById('inputDefaultLocType').value = settings.defaultLocType;
      document.getElementById('newLocType').value = settings.defaultLocType;
      document.getElementById('inputSheetsUrl').value = settings.sheetsUrl || '';
      document.getElementById('appsScriptCodeArea').value = APPS_SCRIPT_TEMPLATE;
      syncLocationsFromInventory();
      updateCloudIndicator();
      updatePendingQueueBadge();
      updateDatalists();
      renderAll();

      if (settings.sheetsUrl && navigator.onLine) {
        syncFromCloud(true);
      }
    });

    window.addEventListener('online', () => {
      if (settings.sheetsUrl) {
        showToast('Conexión recuperada: sincronizando pendientes...');
        syncFromCloud(true);
      }
    });

    function syncLocationsFromInventory() {
      const existingMap = new Map();
      locationsMaster.forEach(l => {
        const cleanUbi = String(l.ubi || '').trim();
        if (!cleanUbi || cleanUbi === '-') return;
        existingMap.set(cleanUbi.toLowerCase(), {
          ubi: cleanUbi,
          tipo: normalizeStorageType(l.tipo, cleanUbi),
          zona: l.zona || ''
        });
      });

      inventory.forEach(item => {
        const u = (item.ubi || '').trim();
        if (u && u !== '-' && Number(item.qty) > 0) {
          const key = u.toLowerCase();
          if (!existingMap.has(key)) {
            existingMap.set(key, {
              ubi: u,
              tipo: normalizeStorageType(item.tipoUbi, u),
              zona: item.descUbi || ''
            });
          } else {
            existingMap.get(key).tipo = normalizeStorageType(existingMap.get(key).tipo, u);
          }
        }
      });

      locationsMaster = [...existingMap.values()].filter(loc => {
        const tipo = normalizeStorageType(loc.tipo, loc.ubi);
        loc.tipo = tipo;
        if (tipo === 'Arrume negro') {
          return getStockForUbi(loc.ubi) > 0;
        }
        return true;
      });
    }

    function ensureLocationExists(ubiCode, explicitType = null) {
      const cleanUbi = String(ubiCode || '').trim();
      if (!cleanUbi || cleanUbi === '-') return;
      const tipo = normalizeStorageType(explicitType, cleanUbi);
      const hasStock = getStockForUbi(cleanUbi) > 0;

      if (tipo === 'Arrume negro' && !hasStock) {
        locationsMaster = locationsMaster.filter(l => l.ubi.toLowerCase() !== cleanUbi.toLowerCase());
        return;
      }

      const idx = locationsMaster.findIndex(l => l.ubi.toLowerCase() === cleanUbi.toLowerCase());
      if (idx === -1) {
        locationsMaster.push({ ubi: cleanUbi, tipo, zona: '' });
      } else {
        locationsMaster[idx].tipo = tipo;
      }
    }

    function saveLocal() {
      syncLocationsFromInventory();
      localStorage.setItem(STORAGE_KEYS.INVENTORY, JSON.stringify(inventory));
      localStorage.setItem(STORAGE_KEYS.KARDEX, JSON.stringify(kardex));
      localStorage.setItem(STORAGE_KEYS.CATALOG, JSON.stringify(catalog));
      localStorage.setItem(STORAGE_KEYS.LOCATIONS, JSON.stringify(locationsMaster));
      localStorage.setItem(STORAGE_KEYS.SETTINGS, JSON.stringify(settings));
      savePendingQueue();
      updateDatalists();
    }

    function updateDatalists() {
      const ext1Set = new Set(catalog.map(c => c.ext1).filter(Boolean));
      const ext2Set = new Set(catalog.map(c => c.ext2).filter(Boolean));
      const descUbiSet = new Set(['PUERTAS DE STOCK', 'STOCK', ...catalog.map(c => c.descUbi).filter(Boolean)]);
      const catSet = new Set(['Stock', 'General', 'Ferretería', 'Eléctrico', 'Empaque', 'Materia Prima', 'Producto Terminado', ...catalog.map(c => c.cat).filter(Boolean)]);
      const locSet = new Set(locationsMaster.map(l => l.ubi).filter(Boolean));

      document.getElementById('ext1List').innerHTML = [...ext1Set].map(v => `<option value="${escapeAttr(v)}">`).join('');
      document.getElementById('ext2List').innerHTML = [...ext2Set].map(v => `<option value="${escapeAttr(v)}">`).join('');
      document.getElementById('descUbiList').innerHTML = [...descUbiSet].map(v => `<option value="${escapeAttr(v)}">`).join('');
      document.getElementById('catList').innerHTML = [...catSet].map(v => `<option value="${escapeAttr(v)}">`).join('');
      document.getElementById('locationsDatalist').innerHTML = [...locSet].sort().map(v => `<option value="${escapeAttr(v)}">`).join('');

      const catSelect = document.getElementById('searchCatCategory');
      const currentCatVal = catSelect.value || 'ALL';
      const allCatalogCats = [...new Set(catalog.map(c => (c.cat || 'General').trim()).filter(Boolean))].sort();
      catSelect.innerHTML = `<option value="ALL">Todas las categorías</option>` +
        allCatalogCats.map(c => `<option value="${escapeAttr(c)}">${escapeHtml(c)}</option>`).join('');
      if (allCatalogCats.includes(currentCatVal) || currentCatVal === 'ALL') {
        catSelect.value = currentCatVal;
      }
    }

    function showToast(msg, isError = false) {
      const t = document.getElementById('toast');
      t.textContent = msg;
      t.className = `fixed bottom-5 left-1/2 -translate-x-1/2 px-4 py-2.5 rounded-xl shadow-xl text-xs font-bold z-50 transition-opacity ${isError ? 'bg-rose-600 text-white' : 'bg-slate-900 text-white'}`;
      t.classList.remove('hidden');
      setTimeout(() => t.classList.add('hidden'), 3200);
    }

    function switchTab(tab) {
      ['operar', 'ubicaciones', 'inventario', 'kardex', 'catalogo'].forEach(t => {
        document.getElementById(`view-${t}`).classList.add('hidden');
        document.getElementById(`tab-${t}`).classList.remove('tab-active');
      });
      document.getElementById(`view-${tab}`).classList.remove('hidden');
      document.getElementById(`tab-${tab}`).classList.add('tab-active');
      renderAll();
    }

    function setMode(mode) {
      currentMode = mode;
      ['ENTRADA', 'SALIDA', 'TRASLADO'].forEach(m => {
        const btn = document.getElementById(`btnMode-${m}`);
        btn.className = 'bg-slate-50 text-slate-600 py-2.5 px-2 rounded-xl font-bold text-xs sm:text-sm border border-slate-200 flex items-center justify-center gap-1.5 transition';
      });

      const activeBtn = document.getElementById(`btnMode-${mode}`);
      const submitBtn = document.getElementById('btnSubmitOp');
      const lblUbi1 = document.getElementById('lblUbi1');
      const divUbi2 = document.getElementById('divUbi2');
      const inputUbi2 = document.getElementById('inputUbi2');

      if (mode === 'ENTRADA') {
        activeBtn.className = 'mode-btn-active-in py-2.5 px-2 rounded-xl font-bold text-xs sm:text-sm border flex items-center justify-center gap-1.5 transition';
        lblUbi1.textContent = 'Ubicación Destino *';
        divUbi2.classList.add('hidden');
        inputUbi2.required = false;
        submitBtn.className = 'w-full py-3.5 rounded-xl bg-emerald-600 hover:bg-emerald-500 active:scale-[0.99] text-white font-extrabold text-base shadow-md transition';
        submitBtn.innerHTML = '<span>+ Registrar Entrada</span>';
      } else if (mode === 'SALIDA') {
        activeBtn.className = 'mode-btn-active-out py-2.5 px-2 rounded-xl font-bold text-xs sm:text-sm border flex items-center justify-center gap-1.5 transition';
        lblUbi1.textContent = 'Ubicación Origen (De dónde sale) *';
        divUbi2.classList.add('hidden');
        inputUbi2.required = false;
        submitBtn.className = 'w-full py-3.5 rounded-xl bg-rose-600 hover:bg-rose-500 active:scale-[0.99] text-white font-extrabold text-base shadow-md transition';
        submitBtn.innerHTML = '<span>- Registrar Salida</span>';
      } else if (mode === 'TRASLADO') {
        activeBtn.className = 'mode-btn-active-mov py-2.5 px-2 rounded-xl font-bold text-xs sm:text-sm border flex items-center justify-center gap-1.5 transition';
        lblUbi1.textContent = 'Ubicación Origen (Desde) *';
        divUbi2.classList.remove('hidden');
        inputUbi2.required = true;
        submitBtn.className = 'w-full py-3.5 rounded-xl bg-blue-600 hover:bg-blue-500 active:scale-[0.99] text-white font-extrabold text-base shadow-md transition';
        submitBtn.innerHTML = '<span>⇄ Registrar Traslado</span>';
      }

      updateAvailableStockHint();
    }

    function toggleLock(key) {
      locks[key] = !locks[key];
      const btn = document.getElementById(`lockBtn-${key}`);
      const icon = document.getElementById(`lockIcon-${key}`);
      const text = document.getElementById(`lockText-${key}`);
      if (locks[key]) {
        btn.className = 'text-xs font-bold px-2 py-0.5 rounded-md bg-amber-100 text-amber-800 flex items-center gap-1';
        icon.textContent = '🔒';
        text.textContent = 'Fijada';
      } else {
        btn.className = 'text-xs font-semibold px-2 py-0.5 rounded-md bg-slate-100 text-slate-600 flex items-center gap-1';
        icon.textContent = '🔓';
        text.textContent = 'Fijar';
      }
    }

    function adjustQty(delta) {
      const input = document.getElementById('inputQty');
      let val = parseFloat(input.value) || 0;
      val = Math.max(1, val + delta);
      input.value = val;
    }

    function onLocation1Input() {
      const ubiVal = document.getElementById('inputUbi1').value.trim();
      const hint = document.getElementById('ubi1AutoHint');
      const letters = countLetters(ubiVal);
      if (!ubiVal) {
        hint.textContent = 'Auto-detección: 2 letras = Estantería (100% base) • 3 letras = Arrume negro (sobreocupación)';
      } else if (letters === 2) {
        hint.textContent = '✓ 2 letras detectadas → Estantería (capacidad base 100%)';
      } else if (letters === 3) {
        hint.textContent = '✓ 3 letras detectadas → Arrume negro (sobreocupación, solo cuenta con stock)';
      } else {
        hint.textContent = `Letras: ${letters} (tipo: ${getLocationStorageType(ubiVal)})`;
      }
      updateAvailableStockHint();
      renderLocationItemsPanel();
    }

    function getLocationStorageType(ubiCode) {
      const clean = String(ubiCode || '').trim();
      const letters = countLetters(clean);
      if (letters === 2) return 'Estantería';
      if (letters === 3) return 'Arrume negro';
      const found = locationsMaster.find(l => l.ubi.toLowerCase() === clean.toLowerCase());
      return found ? normalizeStorageType(found.tipo, clean) : normalizeStorageType(settings.defaultLocType, clean);
    }

    function renderLocationItemsPanel() {
      const ubiVal = document.getElementById('inputUbi1').value.trim();
      const panel = document.getElementById('locationContentsPanel');
      const title = document.getElementById('locPanelTitle');
      const storageBadge = document.getElementById('locPanelStorageBadge');
      const badge = document.getElementById('locPanelBadge');
      const list = document.getElementById('locPanelList');

      if (!ubiVal) {
        panel.classList.add('hidden');
        return;
      }

      const itemsInUbi = inventory.filter(i => (i.ubi || '').trim().toLowerCase() === ubiVal.toLowerCase());
      const locType = getLocationStorageType(ubiVal);
      title.textContent = ubiVal;
      storageBadge.textContent = locType === 'Arrume negro' ? '⬛ Arrume negro' : '🗄️ Estantería';
      panel.classList.remove('hidden');

      if (itemsInUbi.length === 0) {
        const isMapped = locationsMaster.some(l => l.ubi.toLowerCase() === ubiVal.toLowerCase());
        badge.textContent = 'Vacía (0 unid.)';
        list.innerHTML = `
          <div class="p-4 text-center text-xs text-slate-500">
            ${locType === 'Arrume negro'
              ? 'Arrume negro sin mercancía (sobreocupación activa solo cuando tiene stock).'
              : (isMapped ? 'Esta estantería está creada en el mapa pero actualmente se encuentra vacía.' : 'Esta ubicación aún no tiene mercancía cargada.')}
          </div>`;
        return;
      }

      const totalQty = itemsInUbi.reduce((s, x) => s + Number(x.qty), 0);
      badge.textContent = `${itemsInUbi.length} ítem(s) • ${totalQty} unid.`;

      list.innerHTML = itemsInUbi.map(it => {
        const realIdx = inventory.indexOf(it);
        return `
          <div class="p-3 flex items-center justify-between gap-2 hover:bg-slate-50 transition">
            <div class="min-w-0 space-y-1">
              <div class="flex items-center gap-1.5">
                <span class="font-extrabold text-xs text-blue-700">${escapeHtml(it.ref)}</span>
                ${it.cat ? `<span class="text-[10px] bg-emerald-50 text-emerald-700 border border-emerald-200 px-1.5 rounded font-semibold">${escapeHtml(it.cat)}</span>` : ''}
              </div>
              <p class="font-semibold text-xs sm:text-sm text-slate-800 leading-snug">${escapeHtml(it.desc)}</p>
              <div class="flex flex-wrap gap-1">
                ${it.ext1 ? `<span class="text-[10px] bg-indigo-50 text-indigo-800 border border-indigo-200 px-2 py-0.5 rounded font-bold">${escapeHtml(it.ext1)}</span>` : ''}
                ${it.ext2 ? `<span class="text-[10px] bg-purple-50 text-purple-800 border border-purple-200 px-2 py-0.5 rounded font-bold">${escapeHtml(it.ext2)}</span>` : ''}
                ${it.descUbi ? `<span class="text-[10px] bg-slate-100 text-slate-700 border border-slate-200 px-2 py-0.5 rounded font-medium">${escapeHtml(it.descUbi)}</span>` : ''}
              </div>
            </div>
            <div class="text-right shrink-0 space-y-1.5">
              <p class="font-extrabold text-sm sm:text-base text-slate-900">${it.qty}</p>
              <div class="flex flex-wrap justify-end gap-1">
                <button type="button" onclick="loadItemIntoForm(${realIdx}, 'ENTRADA')" class="text-[10px] sm:text-[11px] font-bold bg-emerald-50 text-emerald-700 border border-emerald-200 px-2 py-0.5 rounded-lg">+ Ent.</button>
                <button type="button" onclick="loadItemIntoForm(${realIdx}, 'SALIDA')" class="text-[10px] sm:text-[11px] font-bold bg-rose-50 text-rose-700 border border-rose-200 px-2 py-0.5 rounded-lg">- Sal.</button>
                <button type="button" onclick="loadItemIntoForm(${realIdx}, 'TRASLADO')" class="text-[10px] sm:text-[11px] font-bold bg-blue-50 text-blue-700 border border-blue-200 px-2 py-0.5 rounded-lg">⇄ Mover</button>
              </div>
            </div>
          </div>
        `;
      }).join('');
    }

    function loadItemIntoForm(invIdx, mode) {
      const it = inventory[invIdx];
      if (!it) return;
      setMode(mode);
      document.getElementById('inputUbi1').value = (it.ubi && it.ubi !== '-') ? it.ubi : '';
      document.getElementById('inputRef').value = it.ref;
      document.getElementById('inputDesc').value = it.desc;
      document.getElementById('inputExt1').value = it.ext1 || '';
      document.getElementById('inputExt2').value = it.ext2 || '';
      document.getElementById('inputDescUbi').value = it.descUbi || '';
      document.getElementById('inputCat').value = it.cat || 'General';
      onLocation1Input();

      if (mode === 'TRASLADO') {
        document.getElementById('inputUbi2').focus();
      } else {
        document.getElementById('inputQty').focus();
        document.getElementById('inputQty').select();
      }
      window.scrollTo({ top: 0, behavior: 'smooth' });
      showToast(`Ítem cargado para ${mode}`);
    }

    function onReferenceInput() {
      const refVal = document.getElementById('inputRef').value.trim();
      const badge = document.getElementById('catalogBadge');
      const variantBox = document.getElementById('variantSelectorBox');
      const variantButtons = document.getElementById('variantButtons');

      if (!refVal) {
        badge.textContent = 'Escanea o escribe';
        badge.className = 'text-[11px] font-semibold text-slate-400';
        variantBox.classList.add('hidden');
        updateAvailableStockHint();
        return;
      }

      const matches = catalog.filter(item => item.ref.toLowerCase() === refVal.toLowerCase());

      if (matches.length === 1) {
        applyVariant(matches[0]);
        badge.textContent = '✓ En catálogo';
        badge.className = 'text-[11px] font-bold text-emerald-600';
        variantBox.classList.add('hidden');
      } else if (matches.length > 1) {
        document.getElementById('inputDesc').value = matches[0].desc;
        badge.textContent = `✓ ${matches.length} variantes`;
        badge.className = 'text-[11px] font-bold text-indigo-600';

        variantButtons.innerHTML = matches.map((m, idx) => {
          const label = [m.ext1, m.ext2, m.descUbi].filter(Boolean).join(' • ') || 'Estándar';
          return `<button type="button" onclick="selectCatalogVariant('${escapeAttr(refVal)}', ${idx})" class="bg-white hover:bg-indigo-600 hover:text-white text-indigo-900 border border-indigo-300 text-xs font-bold px-2.5 py-1.5 rounded-lg transition shadow-xs">${escapeHtml(label)}</button>`;
        }).join('');
        variantBox.classList.remove('hidden');
      } else {
        badge.textContent = '+ Nuevo código';
        badge.className = 'text-[11px] font-bold text-blue-600';
        variantBox.classList.add('hidden');
      }
      updateAvailableStockHint();
    }

    function selectCatalogVariant(refVal, idx) {
      const matches = catalog.filter(item => item.ref.toLowerCase() === refVal.toLowerCase());
      if (matches[idx]) {
        applyVariant(matches[idx]);
        showToast('Variante seleccionada');
      }
    }

    function applyVariant(item) {
      document.getElementById('inputDesc').value = item.desc || '';
      document.getElementById('inputExt1').value = item.ext1 || '';
      document.getElementById('inputExt2').value = item.ext2 || '';
      document.getElementById('inputDescUbi').value = item.descUbi || '';
      document.getElementById('inputCat').value = item.cat || 'General';
      updateAvailableStockHint();
    }

    function handleRefKeydown(e) {
      if (e.key === 'Enter') {
        e.preventDefault();
        onReferenceInput();
        document.getElementById('inputQty').focus();
        document.getElementById('inputQty').select();
      }
    }

    function isSameCompositeKey(item, ubi, ref, ext1, ext2, descUbi) {
      return item.ubi === ubi &&
             item.ref === ref &&
             (item.ext1 || '') === (ext1 || '') &&
             (item.ext2 || '') === (ext2 || '') &&
             (item.descUbi || '') === (descUbi || '');
    }

    function getStockAt(ubi, ref, ext1, ext2, descUbi) {
      const found = inventory.find(i => isSameCompositeKey(i, ubi, ref, ext1, ext2, descUbi));
      return found ? Number(found.qty) : 0;
    }

    function updateAvailableStockHint() {
      const box = document.getElementById('stockAlertBox');
      if (currentMode === 'ENTRADA') {
        box.classList.add('hidden');
        return;
      }
      const ubi = document.getElementById('inputUbi1').value.trim();
      const ref = document.getElementById('inputRef').value.trim();
      const ext1 = document.getElementById('inputExt1').value.trim();
      const ext2 = document.getElementById('inputExt2').value.trim();
      const descUbi = document.getElementById('inputDescUbi').value.trim();

      if (!ubi || !ref) {
        box.classList.add('hidden');
        return;
      }
      const qty = getStockAt(ubi, ref, ext1, ext2, descUbi);
      document.getElementById('stockAlertUbi').textContent = ubi;
      document.getElementById('stockAlertQty').textContent = qty;
      box.classList.remove('hidden');
    }

    function useAllStock() {
      const qty = parseFloat(document.getElementById('stockAlertQty').textContent) || 0;
      if (qty > 0) {
        document.getElementById('inputQty').value = qty;
      }
    }

    async function handleOperationSubmit(e) {
      e.preventDefault();

      const ubi1 = document.getElementById('inputUbi1').value.trim();
      const ubi2 = document.getElementById('inputUbi2').value.trim();
      const ref = document.getElementById('inputRef').value.trim();
      const desc = document.getElementById('inputDesc').value.trim();
      const ext1 = document.getElementById('inputExt1').value.trim();
      const ext2 = document.getElementById('inputExt2').value.trim();
      const descUbi = document.getElementById('inputDescUbi').value.trim();
      const cat = document.getElementById('inputCat').value.trim() || 'General';
      const qty = parseFloat(document.getElementById('inputQty').value);

      if (!ubi1 || !ref || !desc || isNaN(qty) || qty <= 0) {
        showToast('Completa ubicación, referencia, descripción y cantidad', true);
        return;
      }

      if (currentMode === 'TRASLADO') {
        if (!ubi2) {
          showToast('Debes indicar la Ubicación Destino para el traslado', true);
          return;
        }
        if (ubi1 === ubi2) {
          showToast('La ubicación origen y destino no pueden ser iguales', true);
          return;
        }
      }

      if (currentMode === 'SALIDA' || currentMode === 'TRASLADO') {
        const available = getStockAt(ubi1, ref, ext1, ext2, descUbi);
        if (qty > available) {
          showToast(`Stock insuficiente para esa variante en "${ubi1}". Disponible: ${available}`, true);
          return;
        }
      }

      const catIdx = catalog.findIndex(c =>
        c.ref === ref &&
        (c.ext1 || '') === ext1 &&
        (c.ext2 || '') === ext2 &&
        (c.descUbi || '') === descUbi
      );
      if (catIdx === -1) {
        catalog.push({ ref, desc, ext1, ext2, descUbi, cat });
      } else {
        catalog[catIdx].desc = desc;
        catalog[catIdx].cat = cat;
      }

      if (currentMode === 'ENTRADA') {
        addStock(ubi1, ref, desc, ext1, ext2, descUbi, cat, qty);
      } else if (currentMode === 'SALIDA') {
        addStock(ubi1, ref, desc, ext1, ext2, descUbi, cat, -qty);
      } else if (currentMode === 'TRASLADO') {
        addStock(ubi1, ref, desc, ext1, ext2, descUbi, cat, -qty);
        addStock(ubi2, ref, desc, ext1, ext2, descUbi, cat, qty);
      }

      ensureLocationExists(ubi1);
      if (currentMode === 'TRASLADO') {
        ensureLocationExists(ubi2);
      }

      const origenCode = currentMode === 'ENTRADA' ? '-' : ubi1;
      const destinoCode = currentMode === 'ENTRADA' ? ubi1 : (currentMode === 'TRASLADO' ? ubi2 : '-');

      const movement = {
        id: 'MOV-' + Date.now() + '-' + Math.floor(Math.random() * 1000),
        fecha: new Date().toLocaleString('es-CO'),
        tipo: currentMode,
        origen: origenCode,
        tipoOrigen: origenCode !== '-' ? getLocationStorageType(origenCode) : '',
        destino: destinoCode,
        tipoDestino: destinoCode !== '-' ? getLocationStorageType(destinoCode) : '',
        ref,
        desc,
        ext1,
        ext2,
        descUbi,
        cat,
        qty,
        operario: settings.operator || 'Operario'
      };
      kardex.unshift(movement);

      enqueueTask({ action: 'registerMovement', movement });
      saveLocal();
      renderAll();

      if (settings.sheetsUrl && navigator.onLine) {
        flushPendingQueue(false);
      } else {
        showToast(`✓ ${currentMode} guardada en cola offline`);
      }

      if (!locks.ubi1) {
        document.getElementById('inputUbi1').value = '';
        document.getElementById('ubi1AutoHint').textContent = 'Auto-detección: 2 letras = Estantería (100% base) • 3 letras = Arrume negro (sobreocupación)';
      }
      if (!locks.ubi2) document.getElementById('inputUbi2').value = '';
      document.getElementById('inputRef').value = '';
      document.getElementById('inputDesc').value = '';
      document.getElementById('inputExt1').value = '';
      document.getElementById('inputExt2').value = '';
      document.getElementById('inputDescUbi').value = '';
      document.getElementById('inputQty').value = '1';
      document.getElementById('stockAlertBox').classList.add('hidden');
      document.getElementById('variantSelectorBox').classList.add('hidden');
      document.getElementById('catalogBadge').textContent = 'Escanea o escribe';
      document.getElementById('catalogBadge').className = 'text-[11px] font-semibold text-slate-400';

      renderLocationItemsPanel();

      if (!locks.ubi1) {
        document.getElementById('inputUbi1').focus();
      } else {
        document.getElementById('inputRef').focus();
      }
    }

    function addStock(ubi, ref, desc, ext1, ext2, descUbi, cat, delta) {
      const idx = inventory.findIndex(i => isSameCompositeKey(i, ubi, ref, ext1, ext2, descUbi));
      if (idx === -1) {
        if (delta > 0) {
          inventory.push({ ubi, ref, desc, ext1, ext2, descUbi, cat, qty: delta });
        }
      } else {
        inventory[idx].qty = Number((inventory[idx].qty + delta).toFixed(4));
        inventory[idx].desc = desc;
        inventory[idx].cat = cat;
        if (inventory[idx].qty <= 0) {
          inventory.splice(idx, 1);
        }
      }
    }

    // ==================== TRASLADO MASIVO DE UBICACIÓN ====================
    function openMoveAllModal(ubiCode) {
      const items = inventory.filter(i => (i.ubi || '').trim().toLowerCase() === String(ubiCode).trim().toLowerCase() && Number(i.qty) > 0);
      if (items.length === 0) {
        showToast('Esta ubicación no tiene mercancía para mover', true);
        return;
      }
      moveAllSourceUbi = ubiCode;
      const totalUnits = items.reduce((s, x) => s + Number(x.qty), 0);
      document.getElementById('moveAllSubtitle').textContent = `Origen: ${ubiCode} • ${items.length} variante(s) • ${totalUnits} unid.`;
      document.getElementById('moveAllSummary').innerHTML = items.map(it =>
        `<div class="flex justify-between gap-2 border-b border-slate-100 pb-1 last:border-0">
          <span class="font-semibold text-slate-800 truncate">${escapeHtml(it.ref)} ${it.ext1 ? `(${escapeHtml(it.ext1)})` : ''}</span>
          <span class="font-extrabold text-blue-700 shrink-0">${it.qty}</span>
        </div>`
      ).join('');
      document.getElementById('moveAllDestInput').value = '';
      document.getElementById('moveAllModal').classList.remove('hidden');
      document.getElementById('moveAllDestInput').focus();
    }

    function closeMoveAllModal() {
      document.getElementById('moveAllModal').classList.add('hidden');
      moveAllSourceUbi = '';
    }

    function confirmMoveAllLocation() {
      const originUbi = moveAllSourceUbi.trim();
      const destUbi = document.getElementById('moveAllDestInput').value.trim();

      if (!destUbi) {
        showToast('Indica la ubicación destino', true);
        return;
      }
      if (originUbi.toLowerCase() === destUbi.toLowerCase()) {
        showToast('El destino debe ser distinto al origen', true);
        return;
      }

      const itemsToMove = inventory
        .filter(i => (i.ubi || '').trim().toLowerCase() === originUbi.toLowerCase() && Number(i.qty) > 0)
        .map(i => ({ ...i }));

      if (itemsToMove.length === 0) {
        showToast('No hay mercancía pendiente por mover', true);
        closeMoveAllModal();
        return;
      }

      const tipoOrigen = getLocationStorageType(originUbi);
      const tipoDestino = getLocationStorageType(destUbi);
      const nowStr = new Date().toLocaleString('es-CO');

      itemsToMove.forEach((it, idx) => {
        const qty = Number(it.qty);
        const cat = it.cat || 'General';
        addStock(originUbi, it.ref, it.desc, it.ext1 || '', it.ext2 || '', it.descUbi || '', cat, -qty);
        addStock(destUbi, it.ref, it.desc, it.ext1 || '', it.ext2 || '', it.descUbi || '', cat, qty);

        const movement = {
          id: `MOV-${Date.now()}-${idx}-${Math.floor(Math.random() * 1000)}`,
          fecha: nowStr,
          tipo: 'TRASLADO',
          origen: originUbi,
          tipoOrigen,
          destino: destUbi,
          tipoDestino,
          ref: it.ref,
          desc: it.desc,
          ext1: it.ext1 || '',
          ext2: it.ext2 || '',
          descUbi: it.descUbi || '',
          cat,
          qty,
          operario: settings.operator || 'Operario'
        };
        kardex.unshift(movement);
        enqueueTask({ action: 'registerMovement', movement });
      });

      ensureLocationExists(originUbi);
      ensureLocationExists(destUbi);
      saveLocal();
      renderAll();
      closeMoveAllModal();
      showToast(`✓ ${itemsToMove.length} variante(s) movidas de ${originUbi} a ${destUbi}`);

      if (settings.sheetsUrl && navigator.onLine) {
        flushPendingQueue(false);
      }
    }

    function onNewLocCodeInput() {
      const code = document.getElementById('newLocCode').value.trim();
      const selectEl = document.getElementById('newLocType');
      const noteEl = document.getElementById('newLocAutoNote');
      const letters = countLetters(code);

      if (letters === 2) {
        selectEl.value = 'Estantería';
        noteEl.textContent = '✓ 2 letras → Estantería (forma parte del 100% de capacidad base).';
      } else if (letters === 3) {
        selectEl.value = 'Arrume negro';
        noteEl.textContent = '✓ 3 letras → Arrume negro (sobreocupación; solo cuenta con mercancía).';
      } else {
        noteEl.textContent = '2 letras = Estantería • 3 letras = Arrume negro (otra cantidad de letras usa el selector).';
      }
    }

    async function handleCreateLocation(e) {
      e.preventDefault();
      const code = document.getElementById('newLocCode').value.trim();
      const tipo = normalizeStorageType(document.getElementById('newLocType').value, code);
      const zona = document.getElementById('newLocDesc').value.trim();

      if (!code) {
        showToast('Ingresa el código de la ubicación', true);
        return;
      }

      const hasStock = getStockForUbi(code) > 0;
      if (tipo === 'Arrume negro' && !hasStock) {
        locationsMaster = locationsMaster.filter(l => l.ubi.toLowerCase() !== code.toLowerCase());
        document.getElementById('newLocCode').value = '';
        document.getElementById('newLocDesc').value = '';
        saveLocal();
        renderAll();
        showToast('Arrume negro sin mercancía: no se contabiliza hasta tener stock');
        return;
      }

      const existsIdx = locationsMaster.findIndex(l => l.ubi.toLowerCase() === code.toLowerCase());
      if (existsIdx !== -1) {
        locationsMaster[existsIdx].tipo = tipo;
        if (zona) locationsMaster[existsIdx].zona = zona;
        showToast(`Ubicación "${code}" actualizada (${tipo})`);
      } else {
        locationsMaster.push({ ubi: code, tipo, zona });
        showToast(`✓ Ubicación "${code}" creada (${tipo})`);
      }

      document.getElementById('newLocCode').value = '';
      document.getElementById('newLocDesc').value = '';
      enqueueTask({ action: 'upsertLocation', location: { ubi: code, tipo, zona } });
      saveLocal();
      renderAll();

      if (settings.sheetsUrl && navigator.onLine) {
        flushPendingQueue(true);
      }
    }

    function toggleLocationType(ubiCode) {
      const idx = locationsMaster.findIndex(l => l.ubi.toLowerCase() === ubiCode.toLowerCase());
      if (idx === -1) return;
      const current = normalizeStorageType(locationsMaster[idx].tipo, ubiCode);
      const next = current === 'Estantería' ? 'Arrume negro' : 'Estantería';
      if (next === 'Arrume negro' && getStockForUbi(ubiCode) <= 0) {
        locationsMaster.splice(idx, 1);
        saveLocal();
        renderAll();
        showToast(`${ubiCode} cambiado a Arrume negro sin stock y eliminado de vacías`);
        return;
      }
      locationsMaster[idx].tipo = next;
      enqueueTask({ action: 'upsertLocation', location: { ubi: ubiCode, tipo: next, zona: locationsMaster[idx].zona || '' } });
      saveLocal();
      renderAll();
      showToast(`${ubiCode} ahora es ${next}`);
    }

    function deleteEmptyLocation(ubiCode) {
      const hasStock = getStockForUbi(ubiCode) > 0;
      if (hasStock) {
        showToast('No puedes eliminar una ubicación que tiene mercancía', true);
        return;
      }
      if (!confirm(`¿Eliminar la ubicación vacía "${ubiCode}" del mapa?`)) return;
      locationsMaster = locationsMaster.filter(l => l.ubi.toLowerCase() !== ubiCode.toLowerCase());
      saveLocal();
      renderAll();
      showToast('Ubicación eliminada del mapa');
    }

    function setLocFilter(f) {
      locFilter = f;
      ['ALL', 'OCCUPIED', 'EMPTY'].forEach(k => {
        document.getElementById(`locFilter-${k}`).className = k === f
          ? 'flex-1 py-1.5 rounded-lg bg-slate-800 text-white'
          : 'flex-1 py-1.5 rounded-lg bg-slate-100 text-slate-600';
      });
      renderLocationsMap();
    }

    function setLocTypeFilter(typeName) {
      locTypeFilter = (locTypeFilter === typeName) ? 'ALL' : typeName;
      renderLocationsMap();
    }

    function setLocCategoryFilter(catName) {
      locCategoryFilter = (locCategoryFilter === catName) ? 'ALL' : catName;
      renderLocationsMap();
    }

    function getActiveMapLocations() {
      syncLocationsFromInventory();
      return locationsMaster
        .map(loc => {
          const items = inventory.filter(i => (i.ubi || '').trim().toLowerCase() === loc.ubi.toLowerCase() && Number(i.qty) > 0);
          const totalUnits = items.reduce((s, x) => s + Number(x.qty), 0);
          const isOccupied = totalUnits > 0;
          const tipo = normalizeStorageType(loc.tipo, loc.ubi);
          const rawCats = [...new Set(items.map(x => (x.cat || 'General').trim()).filter(Boolean))];

          let primaryCategory = 'Vacía';
          if (isOccupied) {
            primaryCategory = rawCats.length >= 2 ? 'Mixta' : (rawCats[0] || 'General');
          }

          const descUbis = [...new Set(items.map(x => x.descUbi).filter(Boolean))];
          return {
            ubi: loc.ubi,
            tipo,
            zona: loc.zona || descUbis[0] || '',
            items,
            totalUnits,
            rawCategories: rawCats,
            primaryCategory,
            isOccupied
          };
        })
        .filter(m => !(m.tipo === 'Arrume negro' && !m.isOccupied));
    }

    function renderLocationsMap() {
      const list = document.getElementById('locationsMapList');
      const shelfBreakdownEl = document.getElementById('shelfCategoryBreakdownList');
      const clearCatBtn = document.getElementById('btnClearCatFilter');
      const clearTypeBtn = document.getElementById('btnClearTypeFilter');
      const q = document.getElementById('searchLocMap').value.trim().toLowerCase();

      const mapData = getActiveMapLocations();

      const shelfLocs = mapData.filter(m => m.tipo === 'Estantería');
      const shelfTotal = shelfLocs.length;
      const shelfOccupied = shelfLocs.filter(m => m.isOccupied).length;
      const shelfEmpty = shelfTotal - shelfOccupied;
      const shelfOccPct = shelfTotal > 0 ? Math.round((shelfOccupied / shelfTotal) * 100) : 0;

      const excessLocs = mapData.filter(m => m.tipo === 'Arrume negro' && m.isOccupied);
      const excessCount = excessLocs.length;
      const excessUnits = excessLocs.reduce((s, m) => s + m.totalUnits, 0);
      const excessPct = shelfTotal > 0 ? Math.round((excessCount / shelfTotal) * 100) : null;

      const combinedTotal = shelfTotal + excessCount;
      const combinedOccupied = shelfOccupied + excessCount;
      const combinedPct = combinedTotal > 0 ? Math.round((combinedOccupied / combinedTotal) * 100) : 0;

      document.getElementById('kpiShelfOccPct').textContent = `${shelfOccPct}%`;
      document.getElementById('kpiShelfOccDetail').textContent = `${shelfOccupied} de ${shelfTotal} estanterías (${shelfEmpty} vacías)`;
      document.getElementById('shelfProgressBar').style.width = `${Math.min(100, shelfOccPct)}%`;

      document.getElementById('kpiExcessPct').textContent = excessPct !== null ? `+${excessPct}%` : `${excessCount} arrumes`;
      document.getElementById('kpiExcessDetail').textContent = `${excessCount} arrume(s) negro(s) • ${excessUnits} unid.`;

      document.getElementById('kpiCombinedPct').textContent = `${combinedPct}%`;
      document.getElementById('kpiCombinedDetail').textContent = `${combinedOccupied} ocup. de ${combinedTotal} ubic. (Est. + Arr.)`;
      document.getElementById('combinedProgressBar').style.width = `${Math.min(100, combinedPct)}%`;

      clearTypeBtn.classList.toggle('hidden', locTypeFilter === 'ALL');

      const shelfCardSelected = locTypeFilter === 'Estantería';
      const shelfCard = document.getElementById('typeCard-Estantería');
      const shelfPctEl = document.getElementById('typePct-Estantería');
      const shelfCntEl = document.getElementById('typeCount-Estantería');
      shelfPctEl.textContent = `${shelfOccupied} ocupadas • ${shelfEmpty} vacías (${shelfOccPct}% ocup.)`;
      shelfCntEl.textContent = `${shelfTotal} estant.`;
      shelfCard.className = shelfCardSelected
        ? 'flex items-center justify-between px-3 py-2 rounded-xl border bg-blue-600 border-blue-700 text-white shadow-xs text-left transition'
        : 'flex items-center justify-between px-3 py-2 rounded-xl border bg-white border-slate-200 text-slate-800 hover:bg-blue-50/60 text-left transition';
      shelfPctEl.className = shelfCardSelected ? 'text-[10px] text-white/85 font-medium' : 'text-[10px] text-slate-500 font-medium';
      shelfCntEl.className = shelfCardSelected
        ? 'text-xs font-extrabold px-2 py-0.5 rounded-lg bg-white/20 text-white shrink-0'
        : 'text-xs font-extrabold px-2 py-0.5 rounded-lg bg-slate-100 text-slate-800 shrink-0';

      const excessCardSelected = locTypeFilter === 'Arrume negro';
      const excessCard = document.getElementById('typeCard-Arrume negro');
      const excessPctEl = document.getElementById('typePct-Arrume negro');
      const excessCntEl = document.getElementById('typeCount-Arrume negro');
      excessPctEl.textContent = excessPct !== null ? `+${excessPct}% exceso vs. base estantería` : 'Sin base de estantería';
      excessCntEl.textContent = `${excessCount} arrume(s)`;
      excessCard.className = excessCardSelected
        ? 'flex items-center justify-between px-3 py-2 rounded-xl border bg-rose-600 border-rose-700 text-white shadow-xs text-left transition'
        : 'flex items-center justify-between px-3 py-2 rounded-xl border bg-white border-slate-200 text-slate-800 hover:bg-rose-50/60 text-left transition';
      excessPctEl.className = excessCardSelected ? 'text-[10px] text-white/85 font-medium' : 'text-[10px] text-rose-700 font-medium';
      excessCntEl.className = excessCardSelected
        ? 'text-xs font-extrabold px-2 py-0.5 rounded-lg bg-white/20 text-white shrink-0'
        : 'text-xs font-extrabold px-2 py-0.5 rounded-lg bg-rose-100 text-rose-800 shrink-0';

      const shelfCatCounts = {};
      shelfLocs.forEach(m => {
        const key = m.primaryCategory;
        shelfCatCounts[key] = (shelfCatCounts[key] || 0) + 1;
      });

      const sortedShelfCats = Object.keys(shelfCatCounts).sort((a, b) => {
        if (a === 'Mixta') return -1;
        if (b === 'Mixta') return 1;
        if (a === 'Vacía') return 1;
        if (b === 'Vacía') return -1;
        return shelfCatCounts[b] - shelfCatCounts[a] || a.localeCompare(b);
      });

      if (locCategoryFilter !== 'ALL' && !shelfCatCounts[locCategoryFilter]) {
        locCategoryFilter = 'ALL';
      }
      clearCatBtn.classList.toggle('hidden', locCategoryFilter === 'ALL');

      if (shelfTotal === 0) {
        shelfBreakdownEl.innerHTML = `<p class="text-xs text-slate-400 col-span-2">Registra ubicaciones de Estantería (2 letras) para calcular la base del 100%.</p>`;
      } else {
        shelfBreakdownEl.innerHTML = sortedShelfCats.map(catName => {
          const count = shelfCatCounts[catName];
          const pctOfShelf = Math.round((count / shelfTotal) * 100);
          const isEmptyCat = catName === 'Vacía';
          const isMixedCat = catName === 'Mixta';
          const isSelected = locCategoryFilter === catName;

          let cardStyle = 'bg-white border-slate-200 text-slate-800 hover:bg-blue-50/60';
          let badgeStyle = 'bg-blue-100 text-blue-900';
          let iconLabel = `🏷️ ${escapeHtml(catName)}`;

          if (isMixedCat) {
            cardStyle = 'bg-purple-50/90 border-purple-200 text-purple-950 hover:bg-purple-100/80';
            badgeStyle = 'bg-purple-200/80 text-purple-950';
            iconLabel = '🔀 Mixta';
          } else if (isEmptyCat) {
            cardStyle = 'bg-amber-50/80 border-amber-200 text-amber-900 hover:bg-amber-100/80';
            badgeStyle = 'bg-amber-200/80 text-amber-950';
            iconLabel = '⬜ Libre / Vacía';
          }

          if (isSelected) {
            if (isMixedCat) {
              cardStyle = 'bg-purple-600 border-purple-700 text-white shadow-xs';
            } else if (isEmptyCat) {
              cardStyle = 'bg-amber-500 border-amber-600 text-white shadow-xs';
            } else {
              cardStyle = 'bg-blue-600 border-blue-700 text-white shadow-xs';
            }
            badgeStyle = 'bg-white/20 text-white';
          }

          return `
            <button type="button" onclick="setLocCategoryFilter('${escapeAttr(catName)}')" class="flex items-center justify-between px-3 py-2 rounded-xl border text-left transition ${cardStyle}">
              <div class="min-w-0 pr-2">
                <p class="text-xs font-extrabold truncate">${iconLabel}</p>
                <p class="text-[10px] ${isSelected ? 'text-white/85' : 'text-slate-500'} font-medium">${count} de ${shelfTotal} estanterías</p>
              </div>
              <span class="text-xs font-extrabold px-2 py-0.5 rounded-lg shrink-0 ${badgeStyle}">
                ${pctOfShelf}%
              </span>
            </button>
          `;
        }).join('');
      }

      const filtered = mapData.filter(m => {
        if (locFilter === 'OCCUPIED' && !m.isOccupied) return false;
        if (locFilter === 'EMPTY' && m.isOccupied) return false;
        if (locTypeFilter !== 'ALL' && m.tipo !== locTypeFilter) return false;
        if (locCategoryFilter !== 'ALL') {
          if (m.tipo !== 'Estantería' || m.primaryCategory !== locCategoryFilter) return false;
        }
        if (!q) return true;
        return (
          m.ubi.toLowerCase().includes(q) ||
          m.tipo.toLowerCase().includes(q) ||
          m.zona.toLowerCase().includes(q) ||
          m.primaryCategory.toLowerCase().includes(q) ||
          m.rawCategories.some(c => c.toLowerCase().includes(q)) ||
          m.items.some(it => it.ref.toLowerCase().includes(q) || it.desc.toLowerCase().includes(q))
        );
      }).sort((a, b) => a.ubi.localeCompare(b.ubi));

      if (filtered.length === 0) {
        list.innerHTML = `<div class="bg-white p-8 rounded-2xl border border-slate-200 text-center text-slate-400 text-sm">No hay ubicaciones que coincidan con el filtro actual.</div>`;
        return;
      }

      list.innerHTML = filtered.map(m => {
        let catBadge = `<span class="text-[10px] font-extrabold bg-emerald-100 text-emerald-800 px-2 py-0.5 rounded-full">${escapeHtml(m.primaryCategory)}</span>`;
        if (m.primaryCategory === 'Mixta') {
          catBadge = `<span class="text-[10px] font-extrabold bg-purple-100 text-purple-800 px-2 py-0.5 rounded-full">🔀 Mixta</span>`;
        } else if (!m.isOccupied) {
          catBadge = `<span class="text-[10px] font-extrabold bg-amber-100 text-amber-800 px-2 py-0.5 rounded-full">Vacía</span>`;
        }

        const typeIcon = m.tipo === 'Arrume negro' ? '⬛' : '🗄️';
        const roleTag = m.tipo === 'Arrume negro'
          ? `<span class="text-[10px] font-bold bg-rose-100 text-rose-800 px-2 py-0.5 rounded-full">Sobreocupación</span>`
          : `<span class="text-[10px] font-bold bg-blue-100 text-blue-800 px-2 py-0.5 rounded-full">Base 100%</span>`;

        return `
          <div class="bg-white rounded-2xl shadow-sm border ${m.tipo === 'Arrume negro' ? 'border-rose-200' : (m.primaryCategory === 'Mixta' ? 'border-purple-200' : (m.isOccupied ? 'border-emerald-200' : 'border-amber-200'))} p-3.5 space-y-2">
            <div class="flex items-start justify-between gap-2">
              <div>
                <div class="flex items-center gap-1.5 flex-wrap">
                  <span class="font-extrabold text-sm sm:text-base text-slate-900">📍 ${escapeHtml(m.ubi)}</span>
                  <button type="button" onclick="toggleLocationType('${escapeAttr(m.ubi)}')" title="Cambiar tipo de ubicación" class="text-[10px] font-bold bg-slate-100 hover:bg-slate-200 text-slate-700 border border-slate-200 px-2 py-0.5 rounded-full transition">
                    ${typeIcon} ${escapeHtml(m.tipo)}
                  </button>
                  ${roleTag}
                  ${catBadge}
                  ${m.isOccupied ? `<span class="text-[10px] font-bold text-slate-500">(${m.totalUnits} unid.)</span>` : ''}
                </div>
                ${m.zona ? `<p class="text-xs text-slate-500 font-medium mt-0.5">Zona: ${escapeHtml(m.zona)}</p>` : ''}
              </div>

              <div class="flex items-center gap-1.5 shrink-0 flex-wrap justify-end">
                ${m.isOccupied ? `
                  <button onclick="openMoveAllModal('${escapeAttr(m.ubi)}')" class="text-xs font-bold bg-indigo-50 text-indigo-700 border border-indigo-200 px-2.5 py-1.5 rounded-xl hover:bg-indigo-100">
                    ⇄ Mover todo
                  </button>
                ` : ''}
                <button onclick="goOperateLocation('${escapeAttr(m.ubi)}')" class="text-xs font-bold bg-blue-50 text-blue-700 border border-blue-200 px-2.5 py-1.5 rounded-xl hover:bg-blue-100">
                  Operar
                </button>
                ${!m.isOccupied && m.tipo === 'Estantería' ? `
                  <button onclick="deleteEmptyLocation('${escapeAttr(m.ubi)}')" class="text-xs font-bold bg-rose-50 text-rose-600 border border-rose-200 px-2 py-1.5 rounded-xl hover:bg-rose-100" title="Eliminar ubicación vacía">
                    ✕
                  </button>
                ` : ''}
              </div>
            </div>

            ${m.isOccupied ? `
              <div class="pt-1 border-t border-slate-100 space-y-1">
                ${m.primaryCategory === 'Mixta' ? `
                  <div class="flex flex-wrap gap-1 items-center">
                    <span class="text-[10px] font-bold text-purple-700">Categorías presentes:</span>
                    ${m.rawCategories.map(c => `<span class="text-[10px] bg-purple-50 text-purple-800 border border-purple-200 px-2 py-0.5 rounded font-bold">${escapeHtml(c)}</span>`).join('')}
                  </div>
                ` : ''}
                <p class="text-xs text-slate-600 truncate">
                  ${m.items.map(it => `${escapeHtml(it.ref)} (${it.qty})`).join(' • ')}
                </p>
              </div>
            ` : `
              <p class="text-[11px] text-amber-700/80">Estantería sin mercancía (Vacía).</p>
            `}
          </div>
        `;
      }).join('');
    }

    function goOperateLocation(ubiCode) {
      switchTab('operar');
      setMode('ENTRADA');
      document.getElementById('inputUbi1').value = ubiCode;
      onLocation1Input();
      document.getElementById('inputRef').focus();
    }

    function exportLocationsCSV() {
      const mapData = getActiveMapLocations();
      const shelfTotal = mapData.filter(m => m.tipo === 'Estantería').length;
      const rows = mapData.map(m => {
        const refs = m.items.map(x => `${x.ref} (${x.qty})`).join(' | ');
        const rolOcupacion = m.tipo === 'Arrume negro'
          ? 'Sobreocupación'
          : (shelfTotal > 0 ? `${Math.round((1 / shelfTotal) * 100)}% de base estantería` : 'Base estantería');
        return [
          m.ubi, m.tipo, rolOcupacion, m.zona || '',
          m.isOccupied ? 'OCUPADA' : 'VACIA', m.primaryCategory,
          m.rawCategories.join(', '), m.totalUnits, refs
        ];
      });
      exportCSV('Informe_Ocupacion_Bodega.csv',
        ['Ubicacion', 'Tipo_Ubicacion', 'Rol_Capacidad', 'Zona_Descripcion', 'Estado', 'Categoria_Principal', 'Categorias_Detalle', 'Unidades_Totales', 'Detalle_Referencias'],
        rows);
    }

    function updateCloudIndicator() {
      const dot = document.getElementById('cloudDot');
      const txt = document.getElementById('cloudStatusText');
      const btn = document.getElementById('btnSyncNow');
      if (settings.sheetsUrl) {
        dot.className = 'w-2 h-2 rounded-full bg-emerald-400 animate-pulse';
        txt.textContent = 'Conectado a Google Sheets';
        btn.classList.remove('hidden');
      } else {
        dot.className = 'w-2 h-2 rounded-full bg-amber-400';
        txt.textContent = 'Modo Local (Sin Sheets)';
        btn.classList.add('hidden');
      }
    }

    async function flushPendingQueue(silent = true) {
      if (!settings.sheetsUrl || !navigator.onLine || isSyncingNow) return;
      if (pendingQueue.length === 0) return;

      const remaining = [];
      let sentCount = 0;

      for (const task of pendingQueue) {
        try {
          const response = await fetch(settings.sheetsUrl, {
            method: 'POST',
            headers: { 'Content-Type': 'text/plain;charset=utf-8' },
            body: JSON.stringify(task)
          });
          const res = await response.json();
          if (res && res.status === 'ok') {
            sentCount++;
          } else {
            remaining.push({ ...task, attempts: (task.attempts || 0) + 1 });
          }
        } catch (err) {
          remaining.push({ ...task, attempts: (task.attempts || 0) + 1 });
        }
      }

      pendingQueue = remaining;
      savePendingQueue();

      if (!silent && sentCount > 0) {
        showToast(`☁️ ${sentCount} pendiente(s) subido(s) a Google Sheets`);
      }
    }

    function mergeKardexSafe(remoteList) {
      const pendingMovs = pendingQueue
        .filter(q => q.action === 'registerMovement' && q.movement && q.movement.id)
        .map(q => q.movement);

      const byId = new Map();
      (Array.isArray(remoteList) ? remoteList : []).forEach(m => {
        if (m && m.id) byId.set(String(m.id), m);
      });
      pendingMovs.forEach(m => {
        byId.set(String(m.id), m);
      });

      return [...byId.values()].sort((a, b) => {
        const ta = parseInt(String(a.id || '').split('-')[1] || '0', 10);
        const tb = parseInt(String(b.id || '').split('-')[1] || '0', 10);
        return tb - ta;
      });
    }

    async function syncFromCloud(silent = false) {
      if (!settings.sheetsUrl || isSyncingNow) return;
      isSyncingNow = true;
      const icon = document.getElementById('syncIcon');
      icon.classList.add('animate-spin');

      try {
        await flushPendingQueue(true);

        const response = await fetch(settings.sheetsUrl + '?action=getAll');
        const data = await response.json();
        if (data.status === 'ok') {
          if (Array.isArray(data.inventory)) inventory = data.inventory;
          kardex = mergeKardexSafe(data.kardex);
          if (Array.isArray(data.catalog) && data.catalog.length > 0) catalog = data.catalog;
          if (Array.isArray(data.locations)) {
            data.locations.forEach(l => {
              const idx = locationsMaster.findIndex(x => x.ubi.toLowerCase() === l.ubi.toLowerCase());
              const normalizedTipo = normalizeStorageType(l.tipo, l.ubi);
              if (idx === -1) locationsMaster.push({ ubi: l.ubi, tipo: normalizedTipo, zona: l.zona || '' });
              else {
                locationsMaster[idx].tipo = normalizedTipo;
                if (l.zona) locationsMaster[idx].zona = l.zona;
              }
            });
          }
          saveLocal();
          renderAll();
          if (!silent) {
            showToast(pendingQueue.length > 0
              ? `Sincronizado con ${pendingQueue.length} pendiente(s) aún en cola`
              : '☁️ Datos actualizados desde Google Sheets');
          }
        } else if (!silent) {
          showToast('Error al leer Google Sheets', true);
        }
      } catch (err) {
        console.error(err);
        if (!silent) showToast('Sin conexión: tus movimientos siguen protegidos en cola', true);
      } finally {
        isSyncingNow = false;
        icon.classList.remove('animate-spin');
      }
    }

    async function testSheetsConnection() {
      const url = document.getElementById('inputSheetsUrl').value.trim();
      if (!url) {
        showToast('Pega primero la URL del script de Google', true);
        return;
      }
      try {
        showToast('Probando conexión...');
        const response = await fetch(url + '?action=getAll');
        const data = await response.json();
        if (data.status === 'ok') {
          showToast('✓ ¡Conexión exitosa con Google Sheets!');
        } else {
          showToast('Respuesta inesperada: ' + JSON.stringify(data), true);
        }
      } catch (err) {
        showToast('Error de conexión. Verifica que el script esté publicado para "Cualquier usuario".', true);
      }
    }

    function toggleAppsScriptHelp() {
      document.getElementById('appsScriptHelperBox').classList.toggle('hidden');
    }

    function copyAppsScriptCode() {
      const area = document.getElementById('appsScriptCodeArea');
      area.select();
      navigator.clipboard?.writeText(area.value).then(() => {
        showToast('✓ Código de Apps Script copiado');
      }).catch(() => {
        document.execCommand('copy');
        showToast('✓ Código de Apps Script copiado');
      });
    }

    function renderAll() {
      renderLocationItemsPanel();
      renderLocationsMap();
      renderInventory();
      renderKardex();
      renderCatalog();
    }

    function setInvGroup(group) {
      invGroupBy = group;
      document.getElementById('invGroup-ubicacion').className = group === 'ubicacion' ? 'px-3 py-1.5 rounded-lg bg-white text-blue-700 shadow-sm' : 'px-3 py-1.5 rounded-lg text-slate-600';
      document.getElementById('invGroup-producto').className = group === 'producto' ? 'px-3 py-1.5 rounded-lg bg-white text-blue-700 shadow-sm' : 'px-3 py-1.5 rounded-lg text-slate-600';
      renderInventory();
    }

    function renderInventory() {
      const list = document.getElementById('inventoryList');
      const q = document.getElementById('searchInv').value.trim().toLowerCase();

      const filtered = inventory.filter(i =>
        i.ubi.toLowerCase().includes(q) ||
        i.ref.toLowerCase().includes(q) ||
        i.desc.toLowerCase().includes(q) ||
        (i.ext1 && i.ext1.toLowerCase().includes(q)) ||
        (i.ext2 && i.ext2.toLowerCase().includes(q)) ||
        (i.descUbi && i.descUbi.toLowerCase().includes(q)) ||
        (i.cat && i.cat.toLowerCase().includes(q))
      );

      const uniqueUbis = new Set(inventory.map(i => i.ubi));
      const totalUnits = inventory.reduce((acc, i) => acc + Number(i.qty), 0);

      document.getElementById('statLocations').textContent = uniqueUbis.size;
      document.getElementById('statSkus').textContent = inventory.length;
      document.getElementById('statUnits').textContent = totalUnits;

      if (filtered.length === 0) {
        list.innerHTML = `<div class="bg-white p-8 rounded-2xl border border-slate-200 text-center text-slate-400 text-sm">No hay mercancía registrada con ese filtro.</div>`;
        return;
      }

      if (invGroupBy === 'ubicacion') {
        const grouped = {};
        filtered.forEach(item => {
          if (!grouped[item.ubi]) grouped[item.ubi] = [];
          grouped[item.ubi].push(item);
        });

        list.innerHTML = Object.keys(grouped).sort().map(ubi => {
          const items = grouped[ubi];
          const subtotal = items.reduce((s, x) => s + Number(x.qty), 0);
          const locType = getLocationStorageType(ubi);
          return `
            <div class="bg-white rounded-2xl shadow-sm border border-slate-200 overflow-hidden">
              <div class="bg-slate-800 text-white px-4 py-2.5 flex items-center justify-between gap-2">
                <div class="flex items-center gap-2 min-w-0">
                  <span class="text-amber-400">📍</span>
                  <span class="font-extrabold text-sm truncate">${escapeHtml(ubi)}</span>
                  <span class="text-[10px] bg-slate-700 text-slate-200 px-2 py-0.5 rounded-full font-semibold shrink-0">${escapeHtml(locType)}</span>
                </div>
                <span class="text-xs bg-slate-700 px-2.5 py-0.5 rounded-full font-bold shrink-0">${subtotal} unid.</span>
              </div>
              <div class="divide-y divide-slate-100">
                ${items.map((it) => {
                  const invRealIndex = inventory.indexOf(it);
                  return `
                  <div class="p-3 flex items-center justify-between gap-2">
                    <div class="min-w-0 space-y-1">
                      <div class="flex items-center gap-1.5">
                        <p class="font-extrabold text-xs text-blue-700">${escapeHtml(it.ref)}</p>
                        ${it.cat ? `<span class="text-[10px] bg-emerald-50 text-emerald-700 border border-emerald-200 px-1.5 py-0.2 rounded font-semibold">${escapeHtml(it.cat)}</span>` : ''}
                      </div>
                      <p class="font-semibold text-sm text-slate-800 leading-snug">${escapeHtml(it.desc)}</p>
                      <div class="flex flex-wrap gap-1 pt-0.5">
                        ${it.ext1 ? `<span class="text-[10px] bg-indigo-50 text-indigo-800 border border-indigo-200 px-2 py-0.5 rounded font-bold">${escapeHtml(it.ext1)}</span>` : ''}
                        ${it.ext2 ? `<span class="text-[10px] bg-purple-50 text-purple-800 border border-purple-200 px-2 py-0.5 rounded font-bold">${escapeHtml(it.ext2)}</span>` : ''}
                        ${it.descUbi ? `<span class="text-[10px] bg-slate-100 text-slate-700 border border-slate-200 px-2 py-0.5 rounded font-medium">${escapeHtml(it.descUbi)}</span>` : ''}
                      </div>
                    </div>
                    <div class="text-right shrink-0 space-y-1.5">
                      <p class="font-extrabold text-base text-slate-900">${it.qty}</p>
                      <div class="flex flex-wrap justify-end gap-1">
                        <button onclick="quickActionByIndex('ENTRADA', ${invRealIndex})" class="text-[11px] font-bold bg-emerald-50 text-emerald-700 border border-emerald-200 px-2 py-0.5 rounded-lg">+ Entrada</button>
                        <button onclick="quickActionByIndex('SALIDA', ${invRealIndex})" class="text-[11px] font-bold bg-rose-50 text-rose-700 border border-rose-200 px-2 py-0.5 rounded-lg">- Salida</button>
                        <button onclick="quickActionByIndex('TRASLADO', ${invRealIndex})" class="text-[11px] font-bold bg-blue-50 text-blue-700 border border-blue-200 px-2 py-0.5 rounded-lg">⇄ Mover</button>
                      </div>
                    </div>
                  </div>
                `}).join('')}
              </div>
            </div>
          `;
        }).join('');
      } else {
        const grouped = {};
        filtered.forEach(item => {
          const key = `${item.ref}||${item.ext1 || ''}||${item.ext2 || ''}||${item.descUbi || ''}`;
          if (!grouped[key]) {
            grouped[key] = { ref: item.ref, desc: item.desc, ext1: item.ext1, ext2: item.ext2, descUbi: item.descUbi, cat: item.cat, total: 0, locs: [] };
          }
          grouped[key].total += Number(item.qty);
          grouped[key].locs.push(item);
        });

        list.innerHTML = Object.keys(grouped).sort().map(k => {
          const prod = grouped[k];
          const firstInvIdx = inventory.indexOf(prod.locs[0]);
          return `
            <div class="bg-white rounded-2xl shadow-sm border border-slate-200 p-3.5 space-y-2">
              <div class="flex items-start justify-between gap-2">
                <div class="space-y-1">
                  <div class="flex items-center gap-1.5">
                    <span class="text-xs font-extrabold text-blue-700">${escapeHtml(prod.ref)}</span>
                    ${prod.cat ? `<span class="text-[10px] bg-emerald-50 text-emerald-700 border border-emerald-200 px-1.5 py-0.2 rounded font-semibold">${escapeHtml(prod.cat)}</span>` : ''}
                  </div>
                  <h4 class="font-bold text-sm text-slate-900">${escapeHtml(prod.desc)}</h4>
                  <div class="flex flex-wrap gap-1">
                    ${prod.ext1 ? `<span class="text-[10px] bg-indigo-50 text-indigo-800 border border-indigo-200 px-2 py-0.5 rounded font-bold">${escapeHtml(prod.ext1)}</span>` : ''}
                    ${prod.ext2 ? `<span class="text-[10px] bg-purple-50 text-purple-800 border border-purple-200 px-2 py-0.5 rounded font-bold">${escapeHtml(prod.ext2)}</span>` : ''}
                    ${prod.descUbi ? `<span class="text-[10px] bg-slate-100 text-slate-700 border border-slate-200 px-2 py-0.5 rounded font-medium">${escapeHtml(prod.descUbi)}</span>` : ''}
                  </div>
                </div>
                <div class="text-right shrink-0 space-y-1.5">
                  <span class="inline-block bg-blue-100 text-blue-900 font-extrabold text-sm px-3 py-1 rounded-xl">${prod.total} unid.</span>
                  <div>
                    <button onclick="quickActionByIndex('ENTRADA', ${firstInvIdx})" class="text-[11px] font-bold bg-emerald-50 text-emerald-700 border border-emerald-200 px-2 py-0.5 rounded-lg">+ Entrada</button>
                  </div>
                </div>
              </div>
              <div class="flex flex-wrap gap-1.5 pt-1">
                ${prod.locs.map(l => `
                  <span class="text-xs bg-slate-100 border border-slate-200 px-2.5 py-1 rounded-lg font-semibold text-slate-700">
                    📍 ${escapeHtml(l.ubi)} (${escapeHtml(getLocationStorageType(l.ubi))}): <strong>${l.qty}</strong>
                  </span>
                `).join('')}
              </div>
            </div>
          `;
        }).join('');
      }
    }

    function quickActionByIndex(mode, idx) {
      const it = inventory[idx];
      if (!it) return;
      switchTab('operar');
      setMode(mode);
      document.getElementById('inputUbi1').value = (it.ubi && it.ubi !== '-') ? it.ubi : '';
      document.getElementById('inputRef').value = it.ref;
      document.getElementById('inputDesc').value = it.desc;
      document.getElementById('inputExt1').value = it.ext1 || '';
      document.getElementById('inputExt2').value = it.ext2 || '';
      document.getElementById('inputDescUbi').value = it.descUbi || '';
      document.getElementById('inputCat').value = it.cat || 'General';
      onLocation1Input();
      if (!document.getElementById('inputUbi1').value) {
        document.getElementById('inputUbi1').focus();
      } else {
        document.getElementById('inputQty').focus();
        document.getElementById('inputQty').select();
      }
    }

    function setKardexFilter(f) {
      kardexFilter = f;
      ['ALL', 'ENTRADA', 'SALIDA', 'TRASLADO'].forEach(k => {
        document.getElementById(`kFilter-${k}`).className = k === f
          ? 'px-3 py-1.5 rounded-lg bg-blue-600 text-white'
          : 'px-3 py-1.5 rounded-lg bg-slate-100 text-slate-600';
      });
      renderKardex();
    }

    function renderKardex() {
      const list = document.getElementById('kardexList');
      const items = kardexFilter === 'ALL' ? kardex : kardex.filter(k => k.tipo === kardexFilter);
      const pendingIds = getPendingMovementIds();

      if (items.length === 0) {
        list.innerHTML = `<div class="bg-white p-8 rounded-2xl border border-slate-200 text-center text-slate-400 text-sm">No hay movimientos registrados.</div>`;
        return;
      }

      list.innerHTML = items.slice(0, 100).map(m => {
        let badgeClass = 'bg-emerald-100 text-emerald-800';
        let routeText = `→ ${escapeHtml(m.destino)}`;
        if (m.tipo === 'SALIDA') {
          badgeClass = 'bg-rose-100 text-rose-800';
          routeText = `Desde: ${escapeHtml(m.origen)}`;
        } else if (m.tipo === 'TRASLADO') {
          badgeClass = 'bg-blue-100 text-blue-800';
          routeText = `${escapeHtml(m.origen)} ⇄ ${escapeHtml(m.destino)}`;
        }

        const isPending = pendingIds.has(String(m.id));
        const syncBadge = isPending
          ? `<span class="text-[10px] font-extrabold px-2 py-0.5 rounded bg-amber-100 text-amber-800">PENDIENTE</span>`
          : `<span class="text-[10px] font-bold px-2 py-0.5 rounded bg-slate-100 text-slate-600">OK</span>`;

        const extSummary = [m.ext1, m.ext2, m.descUbi, m.cat].filter(Boolean).join(' • ');

        return `
          <div class="bg-white p-3 rounded-2xl shadow-sm border ${isPending ? 'border-amber-300' : 'border-slate-200'} flex items-center justify-between gap-2">
            <div class="min-w-0 space-y-0.5">
              <div class="flex items-center gap-1.5 flex-wrap">
                <span class="text-[10px] font-extrabold px-2 py-0.5 rounded uppercase ${badgeClass}">${m.tipo}</span>
                ${syncBadge}
                <span class="text-[11px] text-slate-400">${escapeHtml(m.fecha)}</span>
              </div>
              <p class="font-bold text-sm text-slate-900 truncate">${escapeHtml(m.ref)} — ${escapeHtml(m.desc)}</p>
              ${extSummary ? `<p class="text-[11px] font-bold text-indigo-700 truncate">${escapeHtml(extSummary)}</p>` : ''}
              <p class="text-xs font-semibold text-slate-600">📍 ${routeText} <span class="text-slate-400 font-normal">• ${escapeHtml(m.operario || '')}</span></p>
            </div>
            <div class="text-right shrink-0">
              <span class="font-extrabold text-base text-slate-900">${m.tipo === 'SALIDA' ? '-' : '+'}${m.qty}</span>
            </div>
          </div>
        `;
      }).join('');
    }

    function clearCatalogFilters() {
      document.getElementById('searchCatRefDesc').value = '';
      document.getElementById('searchCatExt').value = '';
      document.getElementById('searchCatCategory').value = 'ALL';
      renderCatalog();
    }

    function renderCatalog() {
      const list = document.getElementById('catalogList');
      const qRefDesc = (document.getElementById('searchCatRefDesc')?.value || '').trim().toLowerCase();
      const qExt = (document.getElementById('searchCatExt')?.value || '').trim().toLowerCase();
      const qCat = document.getElementById('searchCatCategory')?.value || 'ALL';

      document.getElementById('catCount').textContent = catalog.length;

      const filtered = catalog.filter(c => {
        const matchRefDesc = !qRefDesc ||
          (c.ref && c.ref.toLowerCase().includes(qRefDesc)) ||
          (c.desc && c.desc.toLowerCase().includes(qRefDesc)) ||
          (c.descUbi && c.descUbi.toLowerCase().includes(qRefDesc));

        const matchExt = !qExt ||
          (c.ext1 && c.ext1.toLowerCase().includes(qExt)) ||
          (c.ext2 && c.ext2.toLowerCase().includes(qExt));

        const itemCat = (c.cat || 'General').trim();
        const matchCat = qCat === 'ALL' || itemCat.toLowerCase() === qCat.toLowerCase();

        return matchRefDesc && matchExt && matchCat;
      });

      if (filtered.length === 0) {
        list.innerHTML = `<div class="bg-white p-8 rounded-2xl border border-slate-200 text-center text-slate-400 text-sm">No hay variantes que coincidan con los filtros del catálogo.</div>`;
        return;
      }

      list.innerHTML = filtered.slice(0, 120).map((c) => {
        const catRealIdx = catalog.indexOf(c);
        return `
        <div class="bg-white p-3 rounded-xl border border-slate-200 flex items-center justify-between gap-2">
          <div class="min-w-0 space-y-1">
            <div class="flex items-center gap-1.5 flex-wrap">
              <p class="text-xs font-extrabold text-blue-700">${escapeHtml(c.ref)}</p>
              ${c.descUbi ? `<span class="text-[10px] bg-slate-100 text-slate-700 px-2 py-0.5 rounded font-semibold">${escapeHtml(c.descUbi)}</span>` : ''}
              ${c.cat ? `<span class="text-[10px] bg-emerald-50 text-emerald-700 border border-emerald-200 px-2 py-0.5 rounded font-semibold">${escapeHtml(c.cat)}</span>` : ''}
            </div>
            <p class="text-sm font-semibold text-slate-800">${escapeHtml(c.desc)}</p>
            <div class="flex flex-wrap gap-1.5">
              ${c.ext1 ? `<span class="text-[10px] bg-indigo-50 text-indigo-800 border border-indigo-200 px-2 py-0.5 rounded font-bold">Ext 1: ${escapeHtml(c.ext1)}</span>` : ''}
              ${c.ext2 ? `<span class="text-[10px] bg-purple-50 text-purple-800 border border-purple-200 px-2 py-0.5 rounded font-bold">Ext 2: ${escapeHtml(c.ext2)}</span>` : ''}
            </div>
          </div>
          <button onclick="quickEntryFromCatalog(${catRealIdx})" class="shrink-0 text-[11px] font-bold bg-emerald-50 text-emerald-700 border border-emerald-200 px-2.5 py-1.5 rounded-lg hover:bg-emerald-100">+ Entrada</button>
        </div>
      `}).join('');
    }

    function quickEntryFromCatalog(idx) {
      const c = catalog[idx];
      if (!c) return;
      switchTab('operar');
      setMode('ENTRADA');
      if (!locks.ubi1) {
        document.getElementById('inputUbi1').value = '';
        document.getElementById('ubi1AutoHint').textContent = 'Auto-detección: 2 letras = Estantería (100% base) • 3 letras = Arrume negro (sobreocupación)';
      }
      document.getElementById('inputRef').value = c.ref;
      document.getElementById('inputDesc').value = c.desc;
      document.getElementById('inputExt1').value = c.ext1 || '';
      document.getElementById('inputExt2').value = c.ext2 || '';
      document.getElementById('inputDescUbi').value = c.descUbi || '';
      document.getElementById('inputCat').value = c.cat || 'General';
      renderLocationItemsPanel();
      if (!document.getElementById('inputUbi1').value) {
        document.getElementById('inputUbi1').focus();
      } else {
        document.getElementById('inputQty').focus();
        document.getElementById('inputQty').select();
      }
    }

    function startScanner(targetInputId) {
      activeScanTarget = targetInputId;
      document.getElementById('scannerTitle').textContent =
        targetInputId === 'inputRef' ? 'Escanear Referencia (QR / Barras)' : 'Escanear Ubicación (QR)';
      document.getElementById('scannerModal').classList.remove('hidden');

      html5QrCode = new Html5Qrcode("reader");
      html5QrCode.start(
        { facingMode: "environment" },
        { fps: 12, qrbox: { width: 250, height: 180 } },
        (decodedText) => {
          const inputEl = document.getElementById(activeScanTarget);
          inputEl.value = decodedText.trim();
          stopScanner();

          if (activeScanTarget === 'inputRef') {
            onReferenceInput();
            document.getElementById('inputQty').focus();
          } else if (activeScanTarget === 'inputUbi1') {
            onLocation1Input();
          } else if (activeScanTarget === 'newLocCode') {
            onNewLocCodeInput();
          } else if (activeScanTarget === 'moveAllDestInput') {
            document.getElementById('moveAllDestInput').focus();
          } else {
            updateAvailableStockHint();
          }
          showToast('✓ Código leído: ' + decodedText.trim());
        },
        () => {}
      ).catch(err => {
        console.error(err);
        stopScanner();
        showToast('No se pudo abrir la cámara. Verifica permisos HTTPS.', true);
      });
    }

    function stopScanner() {
      document.getElementById('scannerModal').classList.add('hidden');
      if (html5QrCode) {
        html5QrCode.stop().then(() => html5QrCode.clear()).catch(() => {});
        html5QrCode = null;
      }
    }

    function openSettingsModal() {
      document.getElementById('inputDefaultLocType').value = normalizeStorageType(settings.defaultLocType);
      document.getElementById('appsScriptCodeArea').value = APPS_SCRIPT_TEMPLATE;
      document.getElementById('settingsModal').classList.remove('hidden');
    }

    function closeSettingsModal() {
      document.getElementById('settingsModal').classList.add('hidden');
    }

    function saveSettings() {
      settings.operator = document.getElementById('inputOperatorName').value.trim() || 'Operario';
      settings.defaultLocType = normalizeStorageType(document.getElementById('inputDefaultLocType').value);
      settings.sheetsUrl = document.getElementById('inputSheetsUrl').value.trim();
      saveLocal();
      document.getElementById('displayOperator').textContent = settings.operator;
      document.getElementById('newLocType').value = settings.defaultLocType;
      updateCloudIndicator();
      closeSettingsModal();
      renderAll();
      showToast('Configuración guardada');
      if (settings.sheetsUrl && navigator.onLine) {
        syncFromCloud();
      }
    }

    function importCatalogCSV(event) {
      const file = event.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = function(e) {
        const lines = e.target.result.split(/\r?\n/);
        let added = 0;
        lines.forEach((line, index) => {
          if (!line.trim()) return;
          const sep = line.includes(';') ? ';' : ',';
          const parts = line.split(sep).map(s => s.replace(/^"|"$/g, '').trim());
          if (index === 0 && parts[0].toLowerCase().includes('ref')) return;
          if (parts[0] && parts[1]) {
            const ref = parts[0];
            const desc = parts[1];
            const ext1 = parts[2] || '';
            const ext2 = parts[3] || '';
            const descUbi = parts[4] || '';
            const cat = parts[5] || 'General';
            const idx = catalog.findIndex(c =>
              c.ref === ref && (c.ext1 || '') === ext1 && (c.ext2 || '') === ext2 && (c.descUbi || '') === descUbi
            );
            if (idx === -1) catalog.push({ ref, desc, ext1, ext2, descUbi, cat });
            else catalog[idx] = { ref, desc, ext1, ext2, descUbi, cat };
            added++;
          }
        });
        saveLocal();
        renderCatalog();
        showToast(`✓ ${added} variantes cargadas al catálogo`);
      };
      reader.readAsText(file, 'UTF-8');
    }

    function exportCSV(filename, headers, rows) {
      const csvContent = '\uFEFF' + [headers.join(';'), ...rows.map(r => r.map(v => `"${String(v ?? '').replace(/"/g, '""')}"`).join(';'))].join('\n');
      const blob = new Blob([csvContent], { type: 'text/csv;charset=utf-8;' });
      const link = document.createElement('a');
      link.href = URL.createObjectURL(blob);
      link.download = filename;
      link.click();
    }

    function exportInventoryCSV() {
      exportCSV('Inventario_Bodega.csv',
        ['Ubicacion', 'Tipo_Ubicacion', 'Referencia', 'Desc. item', 'Desc. detalle ext. 1', 'Detalle ext. 2', 'Desc. ubicación', 'Categoria', 'Cantidad'],
        inventory.map(i => [i.ubi, getLocationStorageType(i.ubi), i.ref, i.desc, i.ext1, i.ext2, i.descUbi, i.cat, i.qty]));
    }

    function exportKardexCSV() {
      exportCSV('Kardex_Movimientos.csv',
        ['ID', 'Fecha', 'Tipo', 'Origen', 'Tipo_Origen', 'Destino', 'Tipo_Destino', 'Referencia', 'Desc. item', 'Desc. detalle ext. 1', 'Detalle ext. 2', 'Desc. ubicación', 'Categoria', 'Cantidad', 'Operario'],
        kardex.map(k => [k.id, k.fecha, k.tipo, k.origen, k.tipoOrigen || getLocationStorageType(k.origen), k.destino, k.tipoDestino || getLocationStorageType(k.destino), k.ref, k.desc, k.ext1, k.ext2, k.descUbi, k.cat, k.qty, k.operario]));
    }

    function exportCatalogCSV() {
      exportCSV('Catalogo_Variantes.csv',
        ['Referencia', 'Desc. item', 'Desc. detalle ext. 1', 'Detalle ext. 2', 'Desc. ubicación', 'Categoria'],
        catalog.map(c => [c.ref, c.desc, c.ext1, c.ext2, c.descUbi, c.cat]));
    }

    function downloadBackupJSON() {
      const dataStr = JSON.stringify({ inventory, kardex, catalog, locationsMaster, pendingQueue, settings }, null, 2);
      const blob = new Blob([dataStr], { type: 'application/json' });
      const link = document.createElement('a');
      link.href = URL.createObjectURL(blob);
      link.download = `Respaldo_MapeoWMS_${new Date().toISOString().slice(0,10)}.json`;
      link.click();
    }

    function restoreBackupJSON(event) {
      const file = event.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = function(e) {
        try {
          const data = JSON.parse(e.target.result);
          if (data.inventory) inventory = data.inventory;
          if (data.kardex) kardex = data.kardex;
          if (data.catalog) catalog = data.catalog;
          if (data.locationsMaster) locationsMaster = data.locationsMaster;
          if (Array.isArray(data.pendingQueue)) pendingQueue = data.pendingQueue;
          saveLocal();
          renderAll();
          showToast('✓ Respaldo restaurado correctamente');
          closeSettingsModal();
        } catch (err) {
          showToast('Archivo JSON inválido', true);
        }
      };
      reader.readAsText(file);
    }

    function clearAllLocalData() {
      if (!confirm('¿Estás seguro de borrar el inventario, ubicaciones, pendientes y kardex local de este dispositivo?')) return;
      inventory = [];
      kardex = [];
      locationsMaster = [];
      pendingQueue = [];
      saveLocal();
      renderAll();
      showToast('Datos locales reiniciados a cero');
    }

    function escapeHtml(str) {
      return String(str ?? '').replace(/[&<>"']/g, m => ({ '&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;' }[m]));
    }
    function escapeAttr(str) {
      return String(str ?? '').replace(/'/g, "\\'");
    }
  </script>
</body>
</html>
