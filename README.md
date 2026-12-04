[index.html](https://github.com/user-attachments/files/35871355/index.html)
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Capron Vitrified Pvt Ltd — Client Price List</title>
  <script src="https://cdn.tailwindcss.com/3.4.17"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet" />
  <style>
    body { font-family: 'Inter', system-ui, -apple-system, sans-serif; }
    .print-only { display: none; }
    @media print {
      body { background: #fff !important; }
      .no-print { display: none !important; }
      .print-only { display: block !important; }
      input.price-input {
        border: none !important;
        background: transparent !important;
        padding: 0 !important;
        width: auto !important;
        font-weight: 600 !important;
        color: #0f172a !important;
      }
      .shadow-sm { box-shadow: none !important; }
    }
  </style>
</head>
<body class="bg-slate-50 text-slate-900 min-h-screen">
  <div class="max-w-6xl mx-auto px-4 py-6 sm:px-6 lg:px-8">
    <!-- Header & Client Selector -->
    <header class="bg-white rounded-2xl shadow-sm border border-slate-200 p-5 sm:p-6 mb-5">
      <div class="flex flex-col lg:flex-row lg:items-center lg:justify-between gap-4">
        <div>
          <div class="flex flex-wrap items-center gap-2 mb-2">
            <span class="inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-medium bg-amber-50 text-amber-800 border border-amber-200">
              Step 2: Your Price List + Saved Clients
            </span>
            <span class="text-xs text-slate-400 font-medium">600×1200 MM • Ex-Factory (₹ / Sq.Ft.)</span>
          </div>
          <h1 class="text-2xl font-bold text-slate-900 tracking-tight">CAPRON VITRIFIED PVT LTD</h1>
          <p class="text-sm text-slate-500 mt-1">
            Select a client to view or customize Sq.Ft. rates across your 4 categories (19 series). Changes save automatically.
          </p>
        </div>

        <div class="print-only text-right">
          <div class="text-xs font-semibold uppercase tracking-wider text-slate-500">Prepared For</div>
          <div id="printClientName" class="text-base font-bold text-slate-900">Standard (Base Price)</div>
          <div id="printDate" class="text-xs text-slate-500"></div>
        </div>

        <div class="no-print flex flex-col lg:flex-row items-stretch lg:items-end gap-2.5 w-full lg:w-auto">
          <div class="w-full lg:w-60">
            <label for="clientSelect" class="block text-xs font-semibold uppercase tracking-wider text-slate-500 mb-1.5">
              Active Client
            </label>
            <select
              id="clientSelect"
              class="w-full rounded-xl border border-slate-300 bg-slate-50 px-3.5 py-2.5 text-base sm:text-sm font-medium text-slate-800 focus:border-indigo-500 focus:bg-white focus:outline-none focus:ring-2 focus:ring-indigo-200 transition"
            ></select>
          </div>
          <div class="grid grid-cols-2 sm:flex sm:flex-wrap gap-2">
            <button
              id="openAddClientBtn"
              type="button"
              class="px-3.5 py-2.5 rounded-xl bg-slate-900 hover:bg-slate-800 text-white text-sm font-medium transition whitespace-nowrap text-center"
            >
              + Add Client
            </button>
            <button
              id="openSelectSeriesBtn"
              type="button"
              class="px-3.5 py-2.5 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-sm font-medium transition whitespace-nowrap text-center"
            >
              + Select Series
            </button>
            <button
              id="viewPageBtn"
              type="button"
              class="px-3.5 py-2.5 rounded-xl border border-slate-300 bg-white hover:bg-slate-100 text-slate-700 text-sm font-medium transition whitespace-nowrap text-center"
            >
              View Page
            </button>
            <button
              id="downloadImgBtn"
              type="button"
              class="px-3.5 py-2.5 rounded-xl bg-amber-600 hover:bg-amber-700 text-white text-sm font-medium transition whitespace-nowrap text-center"
            >
              Download Image
            </button>
          </div>
        </div>
      </div>

      <!-- Summary & Quick Client Adjustment Strip -->
      <div class="no-print mt-5 pt-4 border-t border-slate-100 flex flex-wrap items-center justify-between gap-3 text-sm">
        <div class="flex flex-wrap items-center gap-3 sm:gap-4">
          <span class="text-slate-600">
            Showing <strong id="visibleCount" class="text-slate-900">19</strong> of <strong id="totalCount" class="text-slate-900">19</strong> series
          </span>
          <span class="text-slate-300">|</span>
          <span class="text-slate-600">
            Custom rates for <strong id="activeClientName" class="text-indigo-700">Standard (Base Price)</strong>:
            <strong id="customCount" class="text-slate-900">0</strong>
          </span>
          <span id="partyFilterBadge" class="hidden inline-flex items-center gap-1.5 px-2.5 py-0.5 rounded-full text-xs font-medium bg-indigo-50 text-indigo-700 border border-indigo-200">
            <span id="partyFilterText">Custom selection</span>
            <button id="clearPartyFilterBtn" type="button" class="text-indigo-500 hover:text-rose-600 font-bold ml-1" title="Show all series">&times;</button>
          </span>
        </div>

        <div id="clientActionsBar" class="flex flex-wrap items-center gap-2 hidden">
          <span class="text-xs text-slate-500 mr-1">Quick adjust all:</span>
          <button type="button" data-offset="-2" class="bulk-offset-btn px-2.5 py-1 rounded-lg border border-slate-200 bg-slate-50 hover:bg-slate-100 text-xs font-medium text-slate-700 transition">-₹2</button>
          <button type="button" data-offset="-1" class="bulk-offset-btn px-2.5 py-1 rounded-lg border border-slate-200 bg-slate-50 hover:bg-slate-100 text-xs font-medium text-slate-700 transition">-₹1</button>
          <button type="button" data-offset="1" class="bulk-offset-btn px-2.5 py-1 rounded-lg border border-slate-200 bg-slate-50 hover:bg-slate-100 text-xs font-medium text-slate-700 transition">+₹1</button>
          <button type="button" data-offset="2" class="bulk-offset-btn px-2.5 py-1 rounded-lg border border-slate-200 bg-slate-50 hover:bg-slate-100 text-xs font-medium text-slate-700 transition">+₹2</button>
          <button
            id="resetAllBtn"
            type="button"
            class="text-xs font-medium text-rose-600 hover:text-rose-700 hover:bg-rose-50 px-2.5 py-1 rounded-lg transition hidden"
          >
            Reset all
          </button>
        </div>
      </div>
    </header>

    <!-- Category Tabs & Search -->
    <section class="no-print mb-5 flex flex-col md:flex-row md:items-center justify-between gap-3">
      <div id="categoryTabs" class="flex flex-wrap gap-2" role="tablist" aria-label="Product Categories"></div>

      <div class="flex items-center gap-2 w-full md:w-auto">
        <div class="relative flex-1 md:w-64">
          <input
            id="searchInput"
            type="search"
            placeholder="Search series or finish..."
            class="w-full rounded-xl border border-slate-300 bg-white pl-3.5 pr-3 py-2 text-sm text-slate-800 placeholder-slate-400 focus:border-indigo-500 focus:outline-none focus:ring-2 focus:ring-indigo-200 transition"
          />
        </div>
        <button
          id="readyStockFilterBtn"
          type="button"
          class="px-3 py-2 rounded-xl border border-slate-300 bg-white text-xs font-medium text-slate-600 hover:bg-slate-100 transition whitespace-nowrap"
        >
          Ready Stock Only
        </button>
      </div>
    </section>

    <!-- Product Price List -->
    <main id="productMainContainer" class="mb-6">
      <!-- Mobile Card View -->
      <div id="mobileProductList" class="md:hidden space-y-3"></div>

      <!-- Desktop Table View -->
      <div class="hidden md:block bg-white rounded-2xl shadow-sm border border-slate-200 overflow-hidden">
        <div class="overflow-x-auto">
        <table class="w-full text-left border-collapse">
          <thead>
            <tr class="bg-slate-900 text-white text-xs font-semibold uppercase tracking-wider">
              <th class="py-3.5 px-4 w-14 text-center">Sr.</th>
              <th class="py-3.5 px-4">Series</th>
              <th class="py-3.5 px-4">Category</th>
              <th class="py-3.5 px-4">Availability</th>
              <th class="py-3.5 px-4">Surface Finish / Description</th>
              <th class="py-3.5 px-4 sm:px-6 text-right">Basic Price / SqFt (₹)</th>
            </tr>
          </thead>
          <tbody id="productTableBody" class="divide-y divide-slate-100 text-sm"></tbody>
        </table>
      </div>

        </div>
      </div>

      <div id="emptyState" class="hidden bg-white rounded-2xl border border-slate-200 py-12 text-center px-4">
        <p class="text-slate-500 text-sm">No series match your current filters.</p>
      </div>
    </main>

    <!-- Packing Details & Terms -->
    <section class="grid grid-cols-1 lg:grid-cols-3 gap-5 mb-6">
      <div class="bg-white rounded-2xl shadow-sm border border-slate-200 p-5">
        <h2 class="text-xs font-bold uppercase tracking-wider text-slate-500 mb-3">Packing Details</h2>
        <dl class="grid grid-cols-2 gap-y-2.5 text-sm">
          <dt class="text-slate-500">Size</dt>
          <dd class="font-semibold text-slate-900 text-right">600×1200 MM</dd>
          <dt class="text-slate-500">Thickness (Approx.)</dt>
          <dd class="font-semibold text-slate-900 text-right">8.50 mm</dd>
          <dt class="text-slate-500">Coverage</dt>
          <dd class="font-semibold text-slate-900 text-right">15.50 Sq.Ft</dd>
          <dt class="text-slate-500">Packing</dt>
          <dd class="font-semibold text-slate-900 text-right">2 Pcs.</dd>
          <dt class="text-slate-500">Weight (Per Box)</dt>
          <dd class="font-semibold text-slate-900 text-right">27.00 Kgs</dd>
        </dl>
      </div>

      <div class="lg:col-span-2 bg-white rounded-2xl shadow-sm border border-slate-200 p-5">
        <h2 class="text-xs font-bold uppercase tracking-wider text-slate-500 mb-3">Terms &amp; Conditions</h2>
        <ol class="list-decimal list-inside space-y-1 text-xs text-slate-600 leading-relaxed">
          <li>Above prices are ex-factory basic prices per Sq.Ft.</li>
          <li>GST, transit insurance and transportation are extra to above prices.</li>
          <li>Upto 2% is normal transit damage / breakage, no insurance claim for such issues.</li>
          <li>Our responsibility ceases after the dispatch of goods from our premises.</li>
          <li>No complaints to be entertained after laying of the tiles.</li>
          <li>Prices are subject to change without prior notice / intimation.</li>
          <li>Subject to Morbi jurisdiction.</li>
        </ol>
      </div>
    </section>

    <footer class="text-center text-xs text-slate-400 pb-4">
      CAPRON VITRIFIED PVT LTD • Survey No. 66/1, Sartanpar Road, Po. Ratavida, Ta. Wankaner - 363621 Dist : Morbi (Guj.) INDIA • +91 93697 93697
    </footer>
  </div>

  <!-- Add Client Modal -->
  <div id="addClientModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/50 p-4 overflow-y-auto">
    <div id="addClientDialog" class="bg-white rounded-2xl shadow-xl border border-slate-200 w-full max-w-md p-6 max-h-[90vh] overflow-y-auto relative">
      <div id="addClientModalHeader" class="flex items-center justify-between mb-4 cursor-move select-none" title="Drag to move">
        <div>
          <h2 class="text-lg font-bold text-slate-900">Add New Client</h2>
          <p class="text-[11px] text-slate-400">Drag header to move</p>
        </div>
        <button id="closeModalBtn" type="button" class="text-slate-400 hover:text-slate-600 text-xl leading-none">&times;</button>
      </div>
      <form id="addClientForm" class="space-y-4">
        <div>
          <label for="newClientName" class="block text-xs font-semibold uppercase tracking-wider text-slate-500 mb-1.5">
            Client / Dealer Name
          </label>
          <input
            id="newClientName"
            type="text"
            required
            placeholder="e.g. Balaji Tiles"
            class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm text-slate-900 focus:border-indigo-500 focus:outline-none focus:ring-2 focus:ring-indigo-200"
          />
        </div>
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
          <div>
            <label for="newClientContactPerson" class="block text-xs font-semibold uppercase tracking-wider text-slate-500 mb-1.5">
              Contact Person
            </label>
            <input
              id="newClientContactPerson"
              type="text"
              placeholder="e.g. Ramesh Patel"
              class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm text-slate-900 focus:border-indigo-500 focus:outline-none focus:ring-2 focus:ring-indigo-200"
            />
          </div>
          <div>
            <label for="newClientContactNumber" class="block text-xs font-semibold uppercase tracking-wider text-slate-500 mb-1.5">
              Contact Number
            </label>
            <input
              id="newClientContactNumber"
              type="tel"
              placeholder="e.g. +91 98765 43210"
              class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm text-slate-900 focus:border-indigo-500 focus:outline-none focus:ring-2 focus:ring-indigo-200"
            />
          </div>
        </div>
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
          <div>
            <label for="newClientCity" class="block text-xs font-semibold uppercase tracking-wider text-slate-500 mb-1.5">
              City
            </label>
            <input
              id="newClientCity"
              type="text"
              placeholder="e.g. Morbi"
              class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm text-slate-900 focus:border-indigo-500 focus:outline-none focus:ring-2 focus:ring-indigo-200"
            />
          </div>
          <div>
            <label for="newClientState" class="block text-xs font-semibold uppercase tracking-wider text-slate-500 mb-1.5">
              State
            </label>
            <input
              id="newClientState"
              type="text"
              placeholder="e.g. Gujarat"
              class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm text-slate-900 focus:border-indigo-500 focus:outline-none focus:ring-2 focus:ring-indigo-200"
            />
          </div>
        </div>
        <div class="flex justify-end gap-2 pt-2">
          <button
            id="cancelModalBtn"
            type="button"
            class="px-4 py-2 rounded-xl border border-slate-200 text-sm font-medium text-slate-600 hover:bg-slate-50 transition"
          >
            Cancel
          </button>
          <button
            type="submit"
            class="px-4 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-sm font-medium transition"
          >
            Save Client
          </button>
        </div>
      </form>
    </div>
  </div>

  <!-- Select Series for Party Modal -->
  <div id="selectSeriesModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/50 p-4">
    <div class="bg-white rounded-2xl shadow-xl border border-slate-200 w-full max-w-2xl max-h-[90vh] flex flex-col">
      <div class="flex items-center justify-between px-6 py-4 border-b border-slate-100">
        <div>
          <h2 class="text-lg font-bold text-slate-900">Select Series for <span id="modalPartyName" class="text-indigo-600">Client</span></h2>
          <p class="text-xs text-slate-500">Choose specific categories or individual series required by this party. Only selected items will show.</p>
        </div>
        <button id="closeSelectSeriesBtn" type="button" class="text-slate-400 hover:text-slate-600 text-xl leading-none">&times;</button>
      </div>

      <div class="px-6 py-3 bg-slate-50 border-b border-slate-100 flex flex-wrap items-center justify-between gap-2">
        <span class="text-xs text-slate-600">
          Selected: <strong id="modalSelectedCount" class="text-slate-900">0</strong> of <strong id="modalTotalCount">19</strong> series
        </span>
        <div class="flex items-center gap-2">
          <button id="selectAllSeriesBtn" type="button" class="px-3 py-1 rounded-lg border border-slate-300 bg-white hover:bg-slate-100 text-xs font-medium text-slate-700 transition">
            Select All
          </button>
          <button id="deselectAllSeriesBtn" type="button" class="px-3 py-1 rounded-lg border border-slate-300 bg-white hover:bg-slate-100 text-xs font-medium text-slate-700 transition">
            Clear All
          </button>
        </div>
      </div>

      <div id="partySeriesChecklist" class="p-6 overflow-y-auto space-y-4"></div>

      <div class="px-6 py-3.5 border-t border-slate-100 bg-slate-50 rounded-b-2xl flex justify-between items-center gap-2">
        <button id="resetPartySeriesBtn" type="button" class="px-3.5 py-2 rounded-xl text-xs font-medium text-rose-600 hover:bg-rose-50 transition">
          Reset (Show All Series)
        </button>
        <div class="flex items-center gap-2">
          <button id="cancelSelectSeriesBtn" type="button" class="px-4 py-2 rounded-xl border border-slate-200 bg-white text-sm font-medium text-slate-600 hover:bg-slate-50 transition">
            Cancel
          </button>
          <button id="applyPartySeriesBtn" type="button" class="px-4 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-sm font-medium transition">
            Apply Selection
          </button>
        </div>
      </div>
    </div>
  </div>

  <!-- View Page Preview Modal -->
  <div id="viewPageModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/60 p-4">
    <div class="bg-white rounded-2xl shadow-2xl border border-slate-200 w-full max-w-4xl max-h-[92vh] flex flex-col">
      <div class="flex items-center justify-between px-6 py-4 border-b border-slate-100">
        <div>
          <h2 class="text-lg font-bold text-slate-900">Price List Preview — <span id="viewModalClientName" class="text-indigo-600">Client</span></h2>
          <p class="text-xs text-slate-500">Review your selected series, stock status, and prices before downloading. Click Back to fix any mistake.</p>
        </div>
        <button id="closeViewModalBtn" type="button" class="text-slate-400 hover:text-slate-600 text-xl leading-none">&times;</button>
      </div>

      <div class="p-4 sm:p-6 overflow-y-auto bg-slate-100 flex justify-center">
        <img id="previewFlyerImg" alt="Price List Preview" class="max-w-full h-auto rounded-xl shadow-md border border-slate-200 bg-white" />
      </div>

      <div class="px-6 py-3.5 border-t border-slate-100 bg-white rounded-b-2xl flex flex-wrap justify-between items-center gap-2">
        <button id="backToEditBtn" type="button" class="px-4 py-2 rounded-xl border border-slate-300 bg-white hover:bg-slate-50 text-sm font-medium text-slate-700 transition">
          &larr; Back to Edit
        </button>
        <button id="modalDownloadImgBtn" type="button" class="px-5 py-2 rounded-xl bg-amber-600 hover:bg-amber-700 text-white text-sm font-semibold transition">
          Download Image
        </button>
      </div>
    </div>
  </div>

  <!-- Toast Notification -->
  <div
    id="toast"
    class="fixed bottom-5 right-5 bg-slate-900 text-white text-xs font-medium px-4 py-2.5 rounded-xl shadow-lg opacity-0 pointer-events-none transition-opacity duration-200"
  ></div>

  <script>
    const STORAGE_KEY = 'capron_price_list_v5';

    // 1. DEFAULT DATA FROM CAPRON VITRIFIED PVT LTD PRICE LIST
    const DEFAULT_CATEGORIES = ['Category D', 'Category C', 'Category B', 'Category A'];

    const DEFAULT_PRODUCTS = [
      // Category D
      { id: 'p1', sr: 1, name: 'GLOSSY / POLISHED', category: 'Category D', availability: '', description: 'BEST IN CLASS GLOSSY', basePrice: 29.00 },
      { id: 'p2', sr: 2, name: 'CARVING (ENDLESS)', category: 'Category D', availability: '', description: 'CARVING (ENDLESS)', basePrice: 32.00 },

      // Category C
      { id: 'p3', sr: 3, name: 'ORIGIN', category: 'Category C', availability: 'READY STOCK', description: 'MATT / PUNCH + CARVING', basePrice: 34.00 },
      { id: 'p4', sr: 4, name: 'TRACE', category: 'Category C', availability: 'READY STOCK', description: 'MATT PUNCH WOODEN', basePrice: 34.00 },
      { id: 'p5', sr: 5, name: 'FLUX', category: 'Category C', availability: '', description: 'STAIN PROOF - NON-REFLECTIVE MARBLE MATT', basePrice: 34.00 },
      { id: 'p6', sr: 6, name: 'FLUX (DÉCOR PUNCH)', category: 'Category C', availability: '', description: 'FLUX FINISH WITH DÉCOR PUNCH', basePrice: 36.00 },
      { id: 'p7', sr: 7, name: 'PRISM (PLAIN / FLORA)', category: 'Category C', availability: 'READY STOCK', description: '15 UNIQUE PASTEL COLORS - MATT PLAIN / FLORA DECORATIVE', basePrice: 39.00 },
      { id: 'p8', sr: 8, name: 'PRISM (PUNCH)', category: 'Category C', availability: 'READY STOCK', description: '15 UNIQUE PASTEL COLORS - MATT 3 PUNCHES', basePrice: 41.00 },

      // Category B
      { id: 'p9', sr: 9, name: 'ASCENT', category: 'Category B', availability: '', description: 'HIGH GLOSSY (Fast Moving 6 Designs in Stock)', basePrice: 37.00 },
      { id: 'p10', sr: 10, name: 'NOVA', category: 'Category B', availability: '', description: 'GHR WITH PUNCH', basePrice: 37.00 },
      { id: 'p11', sr: 11, name: 'VERSE', category: 'Category B', availability: '', description: 'DARK MATT', basePrice: 37.00 },
      { id: 'p19', sr: 12, name: 'VERSE PUNCH', category: 'Category B', availability: '', description: 'DARK MATT - LINER PUNCH (ANTI-SCRATCH)', basePrice: 39.00 },
      { id: 'p12', sr: 13, name: 'CORE', category: 'Category B', availability: 'READY STOCK', description: 'ANTI-SCRATCH (PUNCH)', basePrice: 39.00 },
      { id: 'p13', sr: 14, name: 'KARBON', category: 'Category B', availability: '', description: 'SUPER HIGH GLOSSY (Fast Moving 6 Designs in Stock)', basePrice: 40.00 },
      { id: 'p14', sr: 15, name: 'ZED BLACK', category: 'Category B', availability: '', description: 'SUPER HIGH GLOSSY PLAIN BLACK - MATT (ANTI-SCRATCH)', basePrice: 41.00 },
      { id: 'p15', sr: 16, name: 'GEMS', category: 'Category B', availability: 'READY STOCK', description: 'DÉCOR (ASCENT / KARBON HIGHLIGHTER / MOROCCON)', basePrice: 45.00 },

      // Category A
      { id: 'p16', sr: 17, name: 'AIR', category: 'Category A', availability: 'READY STOCK', description: 'SHAPE', basePrice: 54.00 },
      { id: 'p17', sr: 18, name: 'AIR PRO', category: 'Category A', availability: 'READY STOCK', description: 'SHAPE + GLOSSY GRANULA', basePrice: 62.00 },
      { id: 'p18', sr: 19, name: 'AIR PLUS', category: 'Category A', availability: 'READY STOCK', description: 'SHAPE + MATT GRANULA', basePrice: 62.00 }
    ];

    const DEFAULT_CLIENTS = [
      { id: 'standard', name: 'Standard (Base Price)', contactPerson: '', contactNumber: '', city: '', state: '' }
    ];

    // 2. LOAD / SAVE STATE IN LOCALSTORAGE
    function loadSavedData() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (raw) {
          const parsed = JSON.parse(raw);
          return {
            categories: Array.isArray(parsed.categories) && parsed.categories.length === 4 ? parsed.categories : [...DEFAULT_CATEGORIES],
            products: Array.isArray(parsed.products) ? parsed.products : JSON.parse(JSON.stringify(DEFAULT_PRODUCTS)),
            clients: Array.isArray(parsed.clients) ? parsed.clients : JSON.parse(JSON.stringify(DEFAULT_CLIENTS)),
            clientPrices: parsed.clientPrices && typeof parsed.clientPrices === 'object' ? parsed.clientPrices : {},
            clientSeries: parsed.clientSeries && typeof parsed.clientSeries === 'object' ? parsed.clientSeries : {}
          };
        }
      } catch (err) {
        // Fallback to defaults if storage is unavailable
      }
      return {
        categories: [...DEFAULT_CATEGORIES],
        products: JSON.parse(JSON.stringify(DEFAULT_PRODUCTS)),
        clients: JSON.parse(JSON.stringify(DEFAULT_CLIENTS)),
        clientPrices: {},
        clientSeries: {}
      };
    }

    function saveData() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify({
          categories: appData.categories,
          products: appData.products,
          clients: appData.clients,
          clientPrices: appData.clientPrices,
          clientSeries: appData.clientSeries
        }));
      } catch (err) {
        // Ignore storage quota/sandbox errors gracefully
      }
    }

    const appData = loadSavedData();

    let state = {
      selectedClientId: 'standard',
      selectedCategory: 'All',
      searchQuery: '',
      readyStockOnly: false
    };

    // 3. DOM ELEMENTS
    const clientSelect = document.getElementById('clientSelect');
    const openAddClientBtn = document.getElementById('openAddClientBtn');
    const addClientModal = document.getElementById('addClientModal');
    const addClientDialog = document.getElementById('addClientDialog');
    const addClientModalHeader = document.getElementById('addClientModalHeader');
    const closeModalBtn = document.getElementById('closeModalBtn');
    const cancelModalBtn = document.getElementById('cancelModalBtn');
    const addClientForm = document.getElementById('addClientForm');
    const newClientName = document.getElementById('newClientName');
    const newClientContactPerson = document.getElementById('newClientContactPerson');
    const newClientContactNumber = document.getElementById('newClientContactNumber');
    const newClientCity = document.getElementById('newClientCity');
    const newClientState = document.getElementById('newClientState');

    const categoryTabs = document.getElementById('categoryTabs');
    const searchInput = document.getElementById('searchInput');
    const readyStockFilterBtn = document.getElementById('readyStockFilterBtn');
    const productMainContainer = document.getElementById('productMainContainer');
    const mobileProductList = document.getElementById('mobileProductList');
    const productTableBody = document.getElementById('productTableBody');
    const emptyState = document.getElementById('emptyState');
    const visibleCount = document.getElementById('visibleCount');
    const totalCount = document.getElementById('totalCount');
    const activeClientName = document.getElementById('activeClientName');
    const customCount = document.getElementById('customCount');
    const clientActionsBar = document.getElementById('clientActionsBar');
    const resetAllBtn = document.getElementById('resetAllBtn');
    const viewPageBtn = document.getElementById('viewPageBtn');
    const viewPageModal = document.getElementById('viewPageModal');
    const viewModalClientName = document.getElementById('viewModalClientName');
    const closeViewModalBtn = document.getElementById('closeViewModalBtn');
    const backToEditBtn = document.getElementById('backToEditBtn');
    const modalDownloadImgBtn = document.getElementById('modalDownloadImgBtn');
    const previewFlyerImg = document.getElementById('previewFlyerImg');
    const downloadImgBtn = document.getElementById('downloadImgBtn');
    const printClientName = document.getElementById('printClientName');
    const printDate = document.getElementById('printDate');
    const openSelectSeriesBtn = document.getElementById('openSelectSeriesBtn');
    const selectSeriesModal = document.getElementById('selectSeriesModal');
    const modalPartyName = document.getElementById('modalPartyName');
    const closeSelectSeriesBtn = document.getElementById('closeSelectSeriesBtn');
    const cancelSelectSeriesBtn = document.getElementById('cancelSelectSeriesBtn');
    const applyPartySeriesBtn = document.getElementById('applyPartySeriesBtn');
    const resetPartySeriesBtn = document.getElementById('resetPartySeriesBtn');
    const selectAllSeriesBtn = document.getElementById('selectAllSeriesBtn');
    const deselectAllSeriesBtn = document.getElementById('deselectAllSeriesBtn');
    const partySeriesChecklist = document.getElementById('partySeriesChecklist');
    const modalSelectedCount = document.getElementById('modalSelectedCount');
    const modalTotalCount = document.getElementById('modalTotalCount');
    const partyFilterBadge = document.getElementById('partyFilterBadge');
    const partyFilterText = document.getElementById('partyFilterText');
    const clearPartyFilterBtn = document.getElementById('clearPartyFilterBtn');
    const toast = document.getElementById('toast');

    let toastTimer = null;
    function showToast(message) {
      toast.textContent = message;
      toast.classList.remove('opacity-0');
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => {
        toast.classList.add('opacity-0');
      }, 2200);
    }

    // 4. RENDER FUNCTIONS
    function formatClientLabel(client) {
      if (!client) return 'Standard (Base Price)';
      const loc = [client.city, client.state].filter(Boolean).join(', ');
      return loc ? `${client.name} (${loc})` : client.name;
    }

    function renderClients() {
      clientSelect.innerHTML = appData.clients.map(client =>
        `<option value="${client.id}" ${client.id === state.selectedClientId ? 'selected' : ''}>${formatClientLabel(client)}</option>`
      ).join('');
    }

    function getPartyProducts() {
      const selectedIds = appData.clientSeries[state.selectedClientId];
      if (Array.isArray(selectedIds) && selectedIds.length > 0) {
        return appData.products.filter(p => selectedIds.includes(p.id));
      }
      return appData.products;
    }

    function renderCategoryTabs() {
      const partyProducts = getPartyProducts();
      const activeCats = appData.categories.filter(cat => partyProducts.some(p => p.category === cat));
      if (state.selectedCategory !== 'All' && !activeCats.includes(state.selectedCategory)) {
        state.selectedCategory = 'All';
      }
      const tabs = ['All', ...activeCats];
      categoryTabs.innerHTML = tabs.map(cat => {
        const count = cat === 'All'
          ? partyProducts.length
          : partyProducts.filter(p => p.category === cat).length;
        const isActive = state.selectedCategory === cat;
        const classes = isActive
          ? 'bg-slate-900 text-white border-slate-900 shadow-sm'
          : 'bg-white text-slate-600 border-slate-200 hover:bg-slate-100';
        return `
          <button
            type="button"
            data-category="${cat}"
            class="px-3.5 py-2 rounded-xl border text-xs sm:text-sm font-medium transition ${classes}"
          >
            ${cat} <span class="ml-1 opacity-75">(${count})</span>
          </button>
        `;
      }).join('');
    }

    function getClientPrice(product) {
      if (state.selectedClientId === 'standard') {
        return product.basePrice;
      }
      const overrides = appData.clientPrices[state.selectedClientId] || {};
      return overrides[product.id] !== undefined ? overrides[product.id] : product.basePrice;
    }

    function hasCustomPrice(productId) {
      if (state.selectedClientId === 'standard') return false;
      const overrides = appData.clientPrices[state.selectedClientId] || {};
      return overrides[productId] !== undefined;
    }

    function renderProducts() {
      const partyProducts = getPartyProducts();
      const selectedIds = appData.clientSeries[state.selectedClientId];
      if (Array.isArray(selectedIds) && selectedIds.length > 0) {
        partyFilterBadge.classList.remove('hidden');
        partyFilterText.textContent = `${partyProducts.length} selected series`;
      } else {
        partyFilterBadge.classList.add('hidden');
      }

      const query = state.searchQuery.trim().toLowerCase();
      const filtered = partyProducts.filter(p => {
        const matchesCat = state.selectedCategory === 'All' || p.category === state.selectedCategory;
        const matchesStock = !state.readyStockOnly || p.availability === 'READY STOCK';
        const matchesSearch = !query ||
          p.name.toLowerCase().includes(query) ||
          p.description.toLowerCase().includes(query) ||
          String(p.sr).includes(query);
        return matchesCat && matchesStock && matchesSearch;
      });

      visibleCount.textContent = filtered.length;
      totalCount.textContent = partyProducts.length;

      const currentClient = appData.clients.find(c => c.id === state.selectedClientId);
      const clientLabel = formatClientLabel(currentClient);
      activeClientName.textContent = clientLabel;
      printClientName.textContent = clientLabel;
      printDate.textContent = new Date().toLocaleDateString('en-IN', { day: '2-digit', month: 'short', year: 'numeric' });

      const overridesForClient = appData.clientPrices[state.selectedClientId] || {};
      const customTotal = state.selectedClientId === 'standard' ? 0 : Object.keys(overridesForClient).length;
      customCount.textContent = customTotal;

      if (state.selectedClientId !== 'standard') {
        clientActionsBar.classList.remove('hidden');
        if (customTotal > 0) {
          resetAllBtn.classList.remove('hidden');
        } else {
          resetAllBtn.classList.add('hidden');
        }
      } else {
        clientActionsBar.classList.add('hidden');
      }

      if (filtered.length === 0) {
        productTableBody.innerHTML = '';
        mobileProductList.innerHTML = '';
        emptyState.classList.remove('hidden');
        return;
      }

      emptyState.classList.add('hidden');

      const palette = [
        'bg-amber-50 text-amber-800 border border-amber-200',
        'bg-sky-50 text-sky-800 border border-sky-200',
        'bg-emerald-50 text-emerald-800 border border-emerald-200',
        'bg-purple-50 text-purple-800 border border-purple-200'
      ];
      const categoryColors = {};
      appData.categories.forEach((cat, i) => {
        categoryColors[cat] = palette[i % palette.length];
      });

      productTableBody.innerHTML = filtered.map(product => {
        const isCustom = hasCustomPrice(product.id);
        const displayPrice = getClientPrice(product);
        const badgeClass = categoryColors[product.category] || 'bg-slate-100 text-slate-700';

        return `
          <tr class="hover:bg-slate-50/80 transition">
            <td class="py-3.5 px-4 text-center text-slate-400 font-medium tabular-nums">${product.sr}</td>
            <td class="py-3.5 px-4 font-semibold text-slate-900 whitespace-nowrap">${product.name}</td>
            <td class="py-3.5 px-4 whitespace-nowrap">
              <span class="inline-flex items-center px-2.5 py-0.5 rounded-lg text-xs font-medium ${badgeClass}">
                ${product.category}
              </span>
            </td>
            <td class="py-3.5 px-4 whitespace-nowrap">
              <button
                type="button"
                data-availability-id="${product.id}"
                title="Click to toggle Ready Stock / Not in Stock"
                class="availability-btn inline-flex items-center px-2.5 py-1 rounded-md text-[11px] font-semibold transition cursor-pointer ${
                  product.availability === 'READY STOCK'
                    ? 'bg-emerald-100 text-emerald-800 hover:bg-emerald-200'
                    : 'bg-rose-50 text-rose-700 border border-rose-200 hover:bg-rose-100'
                }"
              >
                ${product.availability === 'READY STOCK' ? 'READY STOCK' : 'NOT IN STOCK'}
              </button>
            </td>
            <td class="py-3.5 px-4 text-slate-600 text-xs sm:text-sm max-w-xs">${product.description}</td>
            <td class="py-3.5 px-4 sm:px-6 text-right whitespace-nowrap">
              <div class="inline-flex items-center justify-end gap-2">
                ${isCustom ? '<span class="no-print text-[10px] font-semibold uppercase tracking-wide text-indigo-700 bg-indigo-50 px-1.5 py-0.5 rounded">Custom</span>' : ''}
                <div class="inline-flex items-center gap-1">
                  <span class="text-xs text-slate-400">₹</span>
                  <input
                    type="number"
                    min="0"
                    step="0.50"
                    value="${displayPrice.toFixed(2)}"
                    data-product-id="${product.id}"
                    aria-label="Basic price for ${product.name}"
                    class="price-input w-24 text-right rounded-lg border ${isCustom ? 'border-indigo-400 bg-indigo-50/40 font-semibold text-indigo-900' : 'border-slate-300 bg-white text-slate-800'} px-2.5 py-1.5 text-sm tabular-nums focus:border-indigo-500 focus:outline-none focus:ring-2 focus:ring-indigo-200 transition"
                  />
                </div>
                ${isCustom ? `
                  <button
                    type="button"
                    data-reset-id="${product.id}"
                    title="Reset to base price"
                    class="reset-btn no-print text-xs text-slate-400 hover:text-rose-600 px-1.5 py-1 rounded transition"
                  >
                    Reset
                  </button>
                ` : ''}
              </div>
            </td>
          </tr>
        `;
      }).join('');

      mobileProductList.innerHTML = filtered.map(product => {
        const isCustom = hasCustomPrice(product.id);
        const displayPrice = getClientPrice(product);
        const badgeClass = categoryColors[product.category] || 'bg-slate-100 text-slate-700';

        return `
          <div class="bg-white rounded-2xl shadow-sm border border-slate-200 p-4 space-y-3">
            <div class="flex items-start justify-between gap-2">
              <div class="min-w-0">
                <div class="flex items-center gap-2">
                  <span class="text-xs font-semibold text-slate-400">#${product.sr}</span>
                  <h3 class="text-base font-bold text-slate-900 truncate">${product.name}</h3>
                </div>
                <p class="text-xs text-slate-500 mt-0.5">${product.description}</p>
              </div>
              <span class="inline-flex items-center px-2.5 py-0.5 rounded-lg text-[11px] font-medium whitespace-nowrap ${badgeClass}">
                ${product.category}
              </span>
            </div>

            <div class="pt-2.5 border-t border-slate-100 flex items-center justify-between gap-3">
              <button
                type="button"
                data-availability-id="${product.id}"
                class="availability-btn inline-flex items-center px-3 py-2 rounded-xl text-xs font-semibold transition cursor-pointer ${
                  product.availability === 'READY STOCK'
                    ? 'bg-emerald-100 text-emerald-800 hover:bg-emerald-200'
                    : 'bg-rose-50 text-rose-700 border border-rose-200 hover:bg-rose-100'
                }"
              >
                ${product.availability === 'READY STOCK' ? 'READY STOCK' : 'NOT IN STOCK'}
              </button>

              <div class="flex items-center gap-2">
                ${isCustom ? `
                  <button
                    type="button"
                    data-reset-id="${product.id}"
                    class="reset-btn text-xs text-rose-600 font-medium px-2 py-1.5 rounded-lg bg-rose-50"
                  >
                    Reset
                  </button>
                ` : ''}
                <div class="inline-flex items-center gap-1">
                  <span class="text-xs font-medium text-slate-400">₹</span>
                  <input
                    type="number"
                    min="0"
                    step="0.50"
                    value="${displayPrice.toFixed(2)}"
                    data-product-id="${product.id}"
                    aria-label="Basic price for ${product.name}"
                    class="price-input w-24 text-right rounded-xl border ${isCustom ? 'border-indigo-400 bg-indigo-50/40 font-semibold text-indigo-900' : 'border-slate-300 bg-white text-slate-800'} px-3 py-2 text-base font-semibold tabular-nums focus:border-indigo-500 focus:outline-none focus:ring-2 focus:ring-indigo-200"
                  />
                </div>
              </div>
            </div>
          </div>
        `;
      }).join('');
    }

    function renderAll() {
      renderCategoryTabs();
      renderProducts();
    }

    // 5. MODAL CONTROLS
    let dragOffsetX = 0;
    let dragOffsetY = 0;

    function openModal() {
      dragOffsetX = 0;
      dragOffsetY = 0;
      addClientDialog.style.transform = 'translate(0px, 0px)';
      addClientModal.classList.remove('hidden');
      addClientModal.classList.add('flex');
      newClientName.focus();
    }

    (function enableDialogDrag() {
      let isDragging = false;
      let startX = 0;
      let startY = 0;

      function startDrag(clientX, clientY) {
        isDragging = true;
        startX = clientX - dragOffsetX;
        startY = clientY - dragOffsetY;
      }

      function onDrag(clientX, clientY) {
        if (!isDragging) return;
        dragOffsetX = clientX - startX;
        dragOffsetY = clientY - startY;
        addClientDialog.style.transform = `translate(${dragOffsetX}px, ${dragOffsetY}px)`;
      }

      function stopDrag() {
        isDragging = false;
      }

      addClientModalHeader.addEventListener('mousedown', (e) => {
        if (e.target.closest('button')) return;
        startDrag(e.clientX, e.clientY);
      });
      document.addEventListener('mousemove', (e) => onDrag(e.clientX, e.clientY));
      document.addEventListener('mouseup', stopDrag);

      addClientModalHeader.addEventListener('touchstart', (e) => {
        if (e.target.closest('button') || !e.touches[0]) return;
        startDrag(e.touches[0].clientX, e.touches[0].clientY);
      }, { passive: true });
      document.addEventListener('touchmove', (e) => {
        if (!isDragging || !e.touches[0]) return;
        onDrag(e.touches[0].clientX, e.touches[0].clientY);
      }, { passive: true });
      document.addEventListener('touchend', stopDrag);
    })();

    function closeModal() {
      addClientModal.classList.add('hidden');
      addClientModal.classList.remove('flex');
      addClientForm.reset();
    }

    openAddClientBtn.addEventListener('click', openModal);
    closeModalBtn.addEventListener('click', closeModal);
    cancelModalBtn.addEventListener('click', closeModal);
    addClientModal.addEventListener('click', (e) => {
      if (e.target === addClientModal) closeModal();
    });

    addClientForm.addEventListener('submit', (e) => {
      e.preventDefault();
      const name = newClientName.value.trim();
      if (!name) return;

      const contactPerson = newClientContactPerson.value.trim();
      const contactNumber = newClientContactNumber.value.trim();
      const city = newClientCity.value.trim();
      const clientState = newClientState.value.trim();
      const newId = 'client_' + Date.now();
      appData.clients.push({ id: newId, name, contactPerson, contactNumber, city, state: clientState });

      state.selectedClientId = newId;
      saveData();
      renderClients();
      renderAll();
      closeModal();
      showToast(`Added client "${name}"`);
    });

    // 6. EVENT LISTENERS
    clientSelect.addEventListener('change', (e) => {
      state.selectedClientId = e.target.value;
      renderAll();
    });

    categoryTabs.addEventListener('click', (e) => {
      const btn = e.target.closest('button[data-category]');
      if (!btn) return;
      state.selectedCategory = btn.dataset.category;
      renderAll();
    });

    searchInput.addEventListener('input', (e) => {
      state.searchQuery = e.target.value;
      renderProducts();
    });

    readyStockFilterBtn.addEventListener('click', () => {
      state.readyStockOnly = !state.readyStockOnly;
      readyStockFilterBtn.className = state.readyStockOnly
        ? 'px-3 py-2 rounded-xl border border-emerald-600 bg-emerald-600 text-xs font-medium text-white transition whitespace-nowrap'
        : 'px-3 py-2 rounded-xl border border-slate-300 bg-white text-xs font-medium text-slate-600 hover:bg-slate-100 transition whitespace-nowrap';
      renderProducts();
    });

    productMainContainer.addEventListener('change', (e) => {
      const input = e.target.closest('.price-input');
      if (!input) return;

      const productId = input.dataset.productId;
      const newPrice = parseFloat(input.value);
      if (isNaN(newPrice) || newPrice < 0) {
        renderProducts();
        return;
      }

      const product = appData.products.find(p => p.id === productId);
      if (!product) return;

      if (state.selectedClientId === 'standard') {
        product.basePrice = newPrice;
        showToast(`Saved base price for ${product.name}`);
      } else {
        if (!appData.clientPrices[state.selectedClientId]) {
          appData.clientPrices[state.selectedClientId] = {};
        }
        appData.clientPrices[state.selectedClientId][productId] = newPrice;
        showToast(`Saved ₹${newPrice.toFixed(2)} for ${product.name}`);
      }
      saveData();
      renderProducts();
    });

    productMainContainer.addEventListener('click', (e) => {
      const availBtn = e.target.closest('.availability-btn');
      if (availBtn) {
        const productId = availBtn.dataset.availabilityId;
        const product = appData.products.find(p => p.id === productId);
        if (!product) return;
        product.availability = product.availability === 'READY STOCK' ? 'NOT IN STOCK' : 'READY STOCK';
        saveData();
        showToast(`${product.name}: ${product.availability}`);
        renderProducts();
        return;
      }

      const btn = e.target.closest('.reset-btn');
      if (!btn) return;
      const productId = btn.dataset.resetId;
      if (appData.clientPrices[state.selectedClientId]) {
        delete appData.clientPrices[state.selectedClientId][productId];
        saveData();
        showToast('Reset to base price');
        renderProducts();
      }
    });

    clientActionsBar.addEventListener('click', (e) => {
      const btn = e.target.closest('.bulk-offset-btn');
      if (!btn || state.selectedClientId === 'standard') return;
      const offset = parseFloat(btn.dataset.offset);
      if (!appData.clientPrices[state.selectedClientId]) {
        appData.clientPrices[state.selectedClientId] = {};
      }
      appData.products.forEach(p => {
        const current = getClientPrice(p);
        appData.clientPrices[state.selectedClientId][p.id] = Math.max(0, Number((current + offset).toFixed(2)));
      });
      saveData();
      showToast(`Adjusted all prices by ${offset > 0 ? '+' : ''}₹${offset}`);
      renderProducts();
    });

    resetAllBtn.addEventListener('click', () => {
      if (state.selectedClientId !== 'standard') {
        appData.clientPrices[state.selectedClientId] = {};
        saveData();
        showToast('Cleared all custom prices for this client');
        renderProducts();
      }
    });

    // 7. VIEW PAGE PREVIEW & DOWNLOAD IMAGE ACTIONS
    const CAPRON_LOGO_URI = "data:image/png;base64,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";
    const capronLogoImg = new Image();
    capronLogoImg.src = CAPRON_LOGO_URI;

    function buildPriceListImageData() {
      const currentClient = appData.clients.find(c => c.id === state.selectedClientId);
      const clientLabel = formatClientLabel(currentClient);
      const query = state.searchQuery.trim().toLowerCase();
      const items = getPartyProducts().filter(p => {
        const matchesCat = state.selectedCategory === 'All' || p.category === state.selectedCategory;
        const matchesStock = !state.readyStockOnly || p.availability === 'READY STOCK';
        const matchesSearch = !query || p.name.toLowerCase().includes(query) || p.description.toLowerCase().includes(query);
        return matchesCat && matchesStock && matchesSearch;
      });

      const W = 1100;
      const M = 44;
      const TW = W - M * 2;
      const rowH = 34;
      const catH = 32;
      const catGroups = appData.categories.filter(c => items.some(i => i.category === c));

      const topHeaderH = 268;
      const tableBannerH = 36;
      const colHeaderH = 44;
      const packingH = 104;
      const termsH = 192;
      const footerH = 115;
      const H = topHeaderH + tableBannerH + colHeaderH + (catGroups.length * catH) + (items.length * rowH) + 18 + packingH + 14 + termsH + footerH;

      const canvas = document.createElement('canvas');
      canvas.width = W;
      canvas.height = H;
      const ctx = canvas.getContext('2d');

      // White page background
      ctx.fillStyle = '#ffffff';
      ctx.fillRect(0, 0, W, H);

      // Logo (top-left)
      if (capronLogoImg.complete && capronLogoImg.naturalWidth > 0) {
        ctx.drawImage(capronLogoImg, M + 18, 28, 126, 126);
      } else {
        ctx.fillStyle = '#dc2626';
        ctx.fillRect(M + 18, 28, 126, 126);
        ctx.fillStyle = '#ffffff';
        ctx.font = 'bold 20px Inter, sans-serif';
        ctx.textAlign = 'center';
        ctx.fillText('CAPRON', M + 81, 98);
        ctx.textAlign = 'left';
      }

      ctx.fillStyle = '#1e293b';
      ctx.font = 'italic 14px Georgia, serif';
      ctx.textAlign = 'center';
      ctx.fillText('Your Final Destination', M + 81, 174);
      ctx.textAlign = 'left';

      // Right branding: EVOLUTION SURFACE
      ctx.fillStyle = '#334155';
      ctx.font = '500 28px Inter, sans-serif';
      ctx.textAlign = 'right';
      ctx.fillText('E V O L U T I O N', W - M - 8, 76);
      ctx.fillStyle = '#475569';
      ctx.font = '400 18px Inter, sans-serif';
      ctx.fillText('S  U  R  F  A  C  E', W - M - 8, 104);

      const now = new Date();
      const dd = String(now.getDate()).padStart(2, '0');
      const mm = String(now.getMonth() + 1).padStart(2, '0');
      const yyyy = now.getFullYear();
      const dateStr = `${dd}-${mm}-${yyyy}`;

      ctx.fillStyle = '#111827';
      ctx.font = 'bold 14px Inter, sans-serif';
      ctx.fillText(`DATE :     ${dateStr}`, W - M - 8, 172);
      ctx.textAlign = 'left';

      // Party Details (Left & Right underlined fields)
      const isStd = !currentClient || currentClient.id === 'standard';
      const partyNameVal = isStd ? '' : (currentClient.name || '');
      const contactPersonVal = isStd ? '' : (currentClient.contactPerson || '');
      const contactNumVal = isStd ? '' : (currentClient.contactNumber || '');
      const cityVal = isStd ? '' : (currentClient.city || '');
      const stateVal = isStd ? '' : (currentClient.state || '');

      ctx.font = 'bold 14px Inter, sans-serif';
      ctx.fillStyle = '#111827';

      function drawField(label, val, x, yPos, lineStartX, lineEndX) {
        ctx.fillStyle = '#111827';
        ctx.font = 'bold 14px Inter, sans-serif';
        ctx.fillText(label, x, yPos);
        ctx.strokeStyle = '#111827';
        ctx.lineWidth = 1.2;
        ctx.beginPath();
        ctx.moveTo(lineStartX, yPos + 4);
        ctx.lineTo(lineEndX, yPos + 4);
        ctx.stroke();
        if (val) {
          ctx.font = '600 14px Inter, sans-serif';
          ctx.fillStyle = '#0f172a';
          ctx.fillText(val, lineStartX + 8, yPos);
        }
      }

      drawField('PARTY NAME :', partyNameVal, M + 20, 198, M + 185, M + 630);
      drawField('CONTACT PERSON :', contactPersonVal, M + 20, 224, M + 185, M + 630);
      drawField('CONTACT NUMBER :', contactNumVal, M + 20, 250, M + 185, M + 630);

      drawField('CITY :', cityVal, M + 700, 198, M + 765, W - M);
      drawField('STATE :', stateVal, M + 700, 224, M + 765, W - M);

      // Column x-positions
      const c0 = M;
      const c1 = M + 58;
      const c2 = M + 290;
      const c3 = M + 426;
      const c4 = M + 876;
      const c5 = W - M;

      let y = topHeaderH;

      // PRICE LIST Banner
      ctx.fillStyle = '#EFE3D5';
      ctx.fillRect(c0, y, TW, tableBannerH);
      ctx.strokeStyle = '#111827';
      ctx.lineWidth = 1.5;
      ctx.strokeRect(c0, y, TW, tableBannerH);
      ctx.fillStyle = '#111827';
      ctx.font = 'bold 18px Inter, sans-serif';
      ctx.textAlign = 'center';
      ctx.fillText('PRICE LIST', W / 2, y + 24);
      // Underline PRICE LIST
      ctx.beginPath();
      ctx.moveTo(W / 2 - 52, y + 27);
      ctx.lineTo(W / 2 + 52, y + 27);
      ctx.stroke();
      ctx.textAlign = 'left';
      y += tableBannerH;

      // Table Column Headers
      ctx.fillStyle = '#EFE3D5';
      ctx.fillRect(c0, y, TW, colHeaderH);
      ctx.strokeStyle = '#111827';
      ctx.lineWidth = 1.2;
      ctx.strokeRect(c0, y, TW, colHeaderH);
      [c1, c2, c3, c4].forEach(cx => {
        ctx.beginPath();
        ctx.moveTo(cx, y);
        ctx.lineTo(cx, y + colHeaderH);
        ctx.stroke();
      });

      ctx.fillStyle = '#111827';
      ctx.font = 'bold 13px Inter, sans-serif';
      ctx.textAlign = 'center';
      ctx.fillText('SR.', (c0 + c1) / 2, y + 19);
      ctx.fillText('NO.', (c0 + c1) / 2, y + 35);
      ctx.fillText('SERIES', (c1 + c2) / 2, y + 27);
      ctx.fillText('AVAILABILITY', (c2 + c3) / 2, y + 27);
      ctx.fillText('SURFACE FINISH / DISCRIPTION', (c3 + c4) / 2, y + 27);
      ctx.fillText('BASIC PRICE /', (c4 + c5) / 2, y + 19);
      ctx.fillText('SQFT (IN Rs.)', (c4 + c5) / 2, y + 35);
      ctx.textAlign = 'left';
      y += colHeaderH;

      // Category Groups & Rows
      let rowNum = 1;
      catGroups.forEach(cat => {
        ctx.fillStyle = '#ffffff';
        ctx.fillRect(c0, y, TW, catH);
        ctx.strokeStyle = '#111827';
        ctx.lineWidth = 1.2;
        ctx.strokeRect(c0, y, TW, catH);
        ctx.fillStyle = '#111827';
        ctx.font = 'bold 14px Inter, sans-serif';
        ctx.textAlign = 'center';
        ctx.fillText(cat.toUpperCase(), W / 2, y + 21);
        ctx.textAlign = 'left';
        y += catH;

        items.filter(i => i.category === cat).forEach(p => {
          ctx.fillStyle = '#ffffff';
          ctx.fillRect(c0, y, TW, rowH);
          ctx.strokeStyle = '#111827';
          ctx.lineWidth = 1;
          ctx.strokeRect(c0, y, TW, rowH);
          [c1, c2, c3, c4].forEach(cx => {
            ctx.beginPath();
            ctx.moveTo(cx, y);
            ctx.lineTo(cx, y + rowH);
            ctx.stroke();
          });

          ctx.fillStyle = '#111827';
          ctx.font = '500 13px Inter, sans-serif';
          ctx.textAlign = 'center';
          ctx.fillText(String(rowNum++), (c0 + c1) / 2, y + 22);
          ctx.textAlign = 'left';

          ctx.font = '600 13px Inter, sans-serif';
          ctx.fillText(p.name, c1 + 10, y + 22);

          if (p.availability === 'READY STOCK') {
            ctx.fillStyle = '#1e3a8a';
            ctx.font = '600 12px Inter, sans-serif';
            ctx.textAlign = 'center';
            ctx.fillText('READY STOCK', (c2 + c3) / 2, y + 22);
            ctx.textAlign = 'left';
          }

          ctx.fillStyle = '#111827';
          ctx.font = '500 12.5px Inter, sans-serif';
          const desc = p.description.length > 56 ? p.description.slice(0, 53) + '...' : p.description;
          ctx.fillText(desc, c3 + 10, y + 22);

          ctx.font = '600 13.5px Inter, sans-serif';
          ctx.textAlign = 'center';
          ctx.fillText(getClientPrice(p).toFixed(2), (c4 + c5) / 2, y + 22);
          ctx.textAlign = 'left';
          y += rowH;
        });
      });

      // PACKING DETAILS Table
      y += 18;
      const pCols = [c0, c0 + 185, c0 + 405, c0 + 625, c0 + 820, c5];
      ctx.fillStyle = '#D6D3D1';
      ctx.fillRect(c0, y, TW, 32);
      ctx.strokeStyle = '#111827';
      ctx.lineWidth = 1.2;
      ctx.strokeRect(c0, y, TW, 32);
      ctx.fillStyle = '#111827';
      ctx.font = 'bold 14px Inter, sans-serif';
      ctx.textAlign = 'center';
      ctx.fillText('PACKING DETAILS', W / 2, y + 21);
      y += 32;

      const pHeaders = ['Size', 'Thickness (Approx.)', 'Coverage', 'Packing', 'Weight (Per Box)'];
      const pVals = ['600x1200 MM', '8.50 mm', '15.50 Sq.Ft', '2 Pcs.', '27.00 Kgs'];

      ctx.fillStyle = '#EFE3D5';
      ctx.fillRect(c0, y, TW, 34);
      ctx.strokeRect(c0, y, TW, 34);
      for (let i = 1; i < pCols.length - 1; i++) {
        ctx.beginPath(); ctx.moveTo(pCols[i], y); ctx.lineTo(pCols[i], y + 34); ctx.stroke();
      }
      ctx.fillStyle = '#111827';
      ctx.font = 'bold 13px Inter, sans-serif';
      pHeaders.forEach((h, i) => ctx.fillText(h, (pCols[i] + pCols[i + 1]) / 2, y + 22));
      y += 34;

      ctx.fillStyle = '#ffffff';
      ctx.fillRect(c0, y, TW, 34);
      ctx.strokeRect(c0, y, TW, 34);
      for (let i = 1; i < pCols.length - 1; i++) {
        ctx.beginPath(); ctx.moveTo(pCols[i], y); ctx.lineTo(pCols[i], y + 34); ctx.stroke();
      }
      ctx.font = '500 13px Inter, sans-serif';
      pVals.forEach((v, i) => ctx.fillText(v, (pCols[i] + pCols[i + 1]) / 2, y + 22));
      ctx.textAlign = 'left';
      y += 34;

      // TERMS & CONDITIONS
      y += 14;
      ctx.fillStyle = '#ffffff';
      ctx.fillRect(c0, y, TW, termsH);
      ctx.strokeStyle = '#111827';
      ctx.lineWidth = 1.2;
      ctx.strokeRect(c0, y, TW, termsH);

      ctx.fillStyle = '#1e3a8a';
      ctx.font = 'bold 13.5px Inter, sans-serif';
      ctx.fillText('TERMS & CONDITIONS:', c0 + 12, y + 24);
      ctx.fillStyle = '#111827';
      const terms = [
        '1. ABOVE PRICES ARE EX-FACTORY BASIC PRICES PER SQ.FT.',
        '2. GST, TRANSIT INSURANCE AND TRANSPORTATION ARE EXTRA TO ABOVE PRICES.',
        '3. UPTO 2% IS NORMAL TRANSIT DAMAGE / BREAKAGE, NO INSURANCE CLAIM FOR SUCH ISSUES.',
        '4. OUR RESPONSIBILITY CEASES AFTER THE DISPATCH OF GOODS FROM OUR PREMISES.',
        '5. NO COMPLAINTS TO BE ENTERTAINED AFTER LAYING OF THE TILES.',
        '6. PRICES ARE SUBJECT TO CHANGE WITHOUT PRIOR NOTICE / INTIMATION.',
        '7. SUBJECT TO MORBI JURISDICTION.'
      ];
      terms.forEach((t, idx) => {
        ctx.font = idx < 2 ? 'bold 12px Inter, sans-serif' : '500 12px Inter, sans-serif';
        ctx.fillText(t, c0 + 12, y + 48 + idx * 21);
      });
      y += termsH;

      // Company Footer
      ctx.textAlign = 'center';
      ctx.fillStyle = '#334155';
      ctx.font = 'bold 20px Inter, sans-serif';
      ctx.fillText('CAPRON VITRIFIED PVT LTD', W / 2, y + 32);
      ctx.font = '500 14px Inter, sans-serif';
      ctx.fillText('CIN No. : U26955GJ2016PTC092369', W / 2, y + 54);

      ctx.font = '400 12.5px Inter, sans-serif';
      ctx.textAlign = 'left';
      ctx.fillText('Survey No. 66/1, Sartanpar Road, Po. Ratavirda,', M + 210, y + 80);
      ctx.fillText('Ta. Wankaner - 363621 Dist.: Morbi (Guj.) INDIA', M + 210, y + 98);
      ctx.fillText('+91 93697 93697', M + 620, y + 80);
      ctx.fillText('Info@capronvitrified.com', M + 620, y + 98);

      const safeName = clientLabel.replace(/[^a-z0-9]+/gi, '_').replace(/^_|_$/g, '');
      return { clientLabel, filename: `Capron_Price_List_${safeName}.png`, dataUrl: canvas.toDataURL('image/png') };
    }

    function downloadPriceListImage() {
      const { clientLabel, filename, dataUrl } = buildPriceListImageData();
      const link = document.createElement('a');
      link.download = filename;
      link.href = dataUrl;
      link.click();
      showToast(`Downloaded price list image for ${clientLabel}`);
    }

    function openViewPageModal() {
      const { clientLabel, dataUrl } = buildPriceListImageData();
      viewModalClientName.textContent = clientLabel;
      previewFlyerImg.src = dataUrl;
      viewPageModal.classList.remove('hidden');
      viewPageModal.classList.add('flex');
    }

    function closeViewPageModal() {
      viewPageModal.classList.add('hidden');
      viewPageModal.classList.remove('flex');
    }

    viewPageBtn.addEventListener('click', openViewPageModal);
    closeViewModalBtn.addEventListener('click', closeViewPageModal);
    backToEditBtn.addEventListener('click', closeViewPageModal);
    viewPageModal.addEventListener('click', (e) => {
      if (e.target === viewPageModal) closeViewPageModal();
    });
    modalDownloadImgBtn.addEventListener('click', downloadPriceListImage);
    downloadImgBtn.addEventListener('click', downloadPriceListImage);

    // 8. SELECT SERIES FOR PARTY MODAL LOGIC
    let tempSelectedIds = new Set();

    function updateModalCount() {
      modalSelectedCount.textContent = tempSelectedIds.size;
      modalTotalCount.textContent = appData.products.length;
    }

    function renderPartyChecklist() {
      partySeriesChecklist.innerHTML = appData.categories.map(cat => {
        const catItems = appData.products.filter(p => p.category === cat);
        const allChecked = catItems.length > 0 && catItems.every(p => tempSelectedIds.has(p.id));
        return `
          <div class="border border-slate-200 rounded-xl overflow-hidden">
            <label class="flex items-center justify-between px-4 py-2.5 bg-slate-50 border-b border-slate-200 cursor-pointer">
              <span class="flex items-center gap-2.5">
                <input
                  type="checkbox"
                  data-cat-toggle="${cat}"
                  ${allChecked ? 'checked' : ''}
                  class="cat-toggle-cb h-4 w-4 rounded border-slate-300 text-indigo-600 focus:ring-indigo-500"
                />
                <span class="text-xs font-bold uppercase tracking-wider text-slate-800">${cat}</span>
              </span>
              <span class="text-xs text-slate-500">${catItems.filter(p => tempSelectedIds.has(p.id)).length} / ${catItems.length}</span>
            </label>
            <div class="divide-y divide-slate-100 bg-white">
              ${catItems.map(p => `
                <label class="flex items-center justify-between gap-3 px-4 py-2 hover:bg-slate-50 cursor-pointer">
                  <span class="flex items-center gap-2.5 min-w-0">
                    <input
                      type="checkbox"
                      data-series-id="${p.id}"
                      ${tempSelectedIds.has(p.id) ? 'checked' : ''}
                      class="series-cb h-4 w-4 rounded border-slate-300 text-indigo-600 focus:ring-indigo-500"
                    />
                    <span class="text-sm font-medium text-slate-900 truncate">${p.sr}. ${p.name}</span>
                    <span class="text-xs text-slate-400 truncate hidden sm:inline">— ${p.description}</span>
                  </span>
                  <span class="text-xs font-semibold text-slate-700 tabular-nums whitespace-nowrap">₹${getClientPrice(p).toFixed(2)}</span>
                </label>
              `).join('')}
            </div>
          </div>
        `;
      }).join('');
      updateModalCount();
    }

    function openSelectSeriesModal() {
      const currentClient = appData.clients.find(c => c.id === state.selectedClientId);
      modalPartyName.textContent = formatClientLabel(currentClient);
      const existing = appData.clientSeries[state.selectedClientId];
      if (Array.isArray(existing) && existing.length > 0) {
        tempSelectedIds = new Set(existing);
      } else {
        tempSelectedIds = new Set(appData.products.map(p => p.id));
      }
      renderPartyChecklist();
      selectSeriesModal.classList.remove('hidden');
      selectSeriesModal.classList.add('flex');
    }

    function closeSelectSeriesModal() {
      selectSeriesModal.classList.add('hidden');
      selectSeriesModal.classList.remove('flex');
    }

    openSelectSeriesBtn.addEventListener('click', openSelectSeriesModal);
    closeSelectSeriesBtn.addEventListener('click', closeSelectSeriesModal);
    cancelSelectSeriesBtn.addEventListener('click', closeSelectSeriesModal);
    selectSeriesModal.addEventListener('click', (e) => {
      if (e.target === selectSeriesModal) closeSelectSeriesModal();
    });

    partySeriesChecklist.addEventListener('change', (e) => {
      const catCb = e.target.closest('.cat-toggle-cb');
      if (catCb) {
        const cat = catCb.dataset.catToggle;
        appData.products.filter(p => p.category === cat).forEach(p => {
          if (catCb.checked) tempSelectedIds.add(p.id);
          else tempSelectedIds.delete(p.id);
        });
        renderPartyChecklist();
        return;
      }

      const seriesCb = e.target.closest('.series-cb');
      if (seriesCb) {
        const id = seriesCb.dataset.seriesId;
        if (seriesCb.checked) tempSelectedIds.add(id);
        else tempSelectedIds.delete(id);
        renderPartyChecklist();
      }
    });

    selectAllSeriesBtn.addEventListener('click', () => {
      tempSelectedIds = new Set(appData.products.map(p => p.id));
      renderPartyChecklist();
    });

    deselectAllSeriesBtn.addEventListener('click', () => {
      tempSelectedIds.clear();
      renderPartyChecklist();
    });

    applyPartySeriesBtn.addEventListener('click', () => {
      if (tempSelectedIds.size === 0) {
        showToast('Please select at least 1 series, or click Reset to show all');
        return;
      }
      if (tempSelectedIds.size === appData.products.length) {
        delete appData.clientSeries[state.selectedClientId];
      } else {
        appData.clientSeries[state.selectedClientId] = Array.from(tempSelectedIds);
      }
      state.selectedCategory = 'All';
      saveData();
      closeSelectSeriesModal();
      renderAll();
      showToast(`Showing ${tempSelectedIds.size} selected series`);
    });

    resetPartySeriesBtn.addEventListener('click', () => {
      delete appData.clientSeries[state.selectedClientId];
      state.selectedCategory = 'All';
      saveData();
      closeSelectSeriesModal();
      renderAll();
      showToast('Showing all series');
    });

    clearPartyFilterBtn.addEventListener('click', () => {
      delete appData.clientSeries[state.selectedClientId];
      state.selectedCategory = 'All';
      saveData();
      renderAll();
      showToast('Showing all series');
    });

    // Initial render
    renderClients();
    renderAll();
  </script>
</body>
</html>
