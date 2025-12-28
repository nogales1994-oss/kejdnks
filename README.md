<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Buscador de Vehículos - Grupo Motos Camy</title>
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <!-- PapaParse for CSV -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/PapaParse/5.3.2/papaparse.min.js"></script>
    <!-- Firebase SDKs -->
    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import { getAuth, signInAnonymously, signInWithCustomToken, onAuthStateChanged } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
        import { getFirestore, doc, setDoc, getDoc } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

        // Configuración Global y Firebase
        const firebaseConfig = JSON.parse(__firebase_config);
        const app = initializeApp(firebaseConfig);
        const auth = getAuth(app);
        const db = getFirestore(app);
        const appId = typeof __app_id !== 'undefined' ? __app_id : 'default-app-id';
        const WHATSAPP_NUMBER = "34689630739";

        // Estado de la Aplicación
        let state = {
            user: null,
            clientsData: [],
            modelsData: [],
            result: null,
            suggestions: []
        };

        // Inicialización de Autenticación
        window.onload = async () => {
            try {
                if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
                    await signInWithCustomToken(auth, __initial_auth_token);
                } else {
                    await signInAnonymously(auth);
                }
            } catch (err) {
                console.error("Error de autenticación:", err);
            }

            onAuthStateChanged(auth, (user) => {
                state.user = user;
                if (user) {
                    loadPersistedData();
                    document.getElementById('status-indicator').innerHTML = `
                        <div class="w-1.5 h-1.5 bg-emerald-500 rounded-full animate-pulse"></div> SISTEMA ACTIVO
                    `;
                }
            });

            // Inicializar iconos de Lucide
            lucide.createIcons();
        };

        // Cargar datos de Firestore
        async function loadPersistedData() {
            if (!state.user) return;
            try {
                const clientsDoc = await getDoc(doc(db, 'artifacts', appId, 'users', state.user.uid, 'database', 'clients'));
                const modelsDoc = await getDoc(doc(db, 'artifacts', appId, 'users', state.user.uid, 'database', 'models'));
                
                if (clientsDoc.exists()) state.clientsData = clientsDoc.data().data;
                if (modelsDoc.exists()) state.modelsData = modelsDoc.data().data;
                
                updateSyncIndicators();
            } catch (err) {
                console.error("Error cargando base de datos:", err);
            }
        }

        // Sincronizar en la Nube
        window.saveToSystem = async () => {
            if (!state.user || (state.clientsData.length === 0 && state.modelsData.length === 0)) return;
            
            const btn = document.getElementById('btn-sync');
            const originalText = btn.innerHTML;
            btn.disabled = true;
            btn.innerHTML = 'SINCRONIZANDO...';

            try {
                if (state.clientsData.length > 0) {
                    await setDoc(doc(db, 'artifacts', appId, 'users', state.user.uid, 'database', 'clients'), { data: state.clientsData });
                }
                if (state.modelsData.length > 0) {
                    await setDoc(doc(db, 'artifacts', appId, 'users', state.user.uid, 'database', 'models'), { data: state.modelsData });
                }
                showStatusMessage('Sincronización finalizada correctamente');
            } catch (err) {
                console.error(err);
                showStatusMessage('Error al sincronizar', true);
            } finally {
                btn.disabled = false;
                btn.innerHTML = originalText;
                updateSyncIndicators();
            }
        };

        // Procesar archivos CSV
        window.handleFileUpload = (event, type) => {
            const file = event.target.files[0];
            if (!file) return;

            Papa.parse(file, {
                header: true,
                skipEmptyLines: true,
                transformHeader: h => h.trim().toLowerCase().normalize("NFD").replace(/[\u0300-\u036f]/g, "").replace(/\s+/g, '_'),
                complete: results => {
                    if (type === 'clients') state.clientsData = results.data;
                    else state.modelsData = results.data;
                    updateSyncIndicators();
                }
            });
        };

        function updateSyncIndicators() {
            document.getElementById('indicator-clients').style.display = state.clientsData.length > 0 ? 'flex' : 'none';
            document.getElementById('indicator-models').style.display = state.modelsData.length > 0 ? 'flex' : 'none';
        }

        // Buscador y Sugerencias
        const searchInput = document.getElementById('search-input');
        const suggestionsBox = document.getElementById('suggestions-box');

        searchInput.addEventListener('input', (e) => {
            const term = e.target.value.toUpperCase();
            if (term.length > 0 && state.clientsData.length > 0) {
                const filtered = state.clientsData.filter(c => 
                    (c.matricula || "").toString().toUpperCase().includes(term) ||
                    (c.nombre || "").toString().toUpperCase().includes(term)
                ).slice(0, 8);
                renderSuggestions(filtered);
            } else {
                suggestionsBox.classList.add('hidden');
            }
        });

        function renderSuggestions(list) {
            if (list.length === 0) {
                suggestionsBox.classList.add('hidden');
                return;
            }
            suggestionsBox.innerHTML = list.map(item => `
                <button onclick="selectVehicle('${item.matricula || item.nombre}')" class="w-full flex items-center justify-between p-6 border-b border-slate-700 last:border-0 hover:bg-indigo-600/20 transition-all text-left group">
                    <div class="flex items-center gap-5">
                        <div class="bg-zinc-800 p-2.5 rounded-xl text-indigo-400 group-hover:bg-indigo-500 group-hover:text-white transition-all">
                            <i data-lucide="car" class="w-5 h-5"></i>
                        </div>
                        <div>
                            <p class="text-white font-black text-xl uppercase">${item.matricula || '---'}</p>
                            <p class="text-zinc-500 font-bold uppercase text-[10px] tracking-widest group-hover:text-indigo-300">${item.nombre || 'Sin nombre'}</p>
                        </div>
                    </div>
                    <i data-lucide="chevron-right" class="text-zinc-700 group-hover:text-white group-hover:translate-x-1"></i>
                </button>
            `).join('');
            suggestionsBox.classList.remove('hidden');
            lucide.createIcons();
        }

        window.selectVehicle = (id) => {
            const client = state.clientsData.find(c => c.matricula === id || c.nombre === id);
            if (!client) return;

            const modelInfo = state.modelsData.find(m => 
                (m.id_modelo || "").toString() === (client.marca_modelo || "").toString()
            );

            state.result = { client, model: modelInfo || null };
            searchInput.value = client.matricula || client.nombre;
            suggestionsBox.classList.add('hidden');
            renderResult();
        };

        function renderResult() {
            const res = state.result;
            const resultsContainer = document.getElementById('results-container');
            
            // Generar botones de enlaces técnicos dinámicamente
            const links = [
                { key: 'url_revision_cliente', label: 'Revisión cliente', icon: 'file-text', variant: 'info' },
                { key: 'url_revision_taller', label: 'Revisión taller', icon: 'wrench', variant: 'warning' },
                { key: 'url_despiece', label: 'Despiece IA', icon: 'settings', variant: 'secondary' },
                { key: 'url_manual_taller', label: 'Manual de taller', icon: 'book-open', variant: 'primary' },
                { key: 'url_esquema_electrico', label: 'Esquema electrico', icon: 'zap', variant: 'success' }
            ];

            const variants = {
                primary: "bg-indigo-600 hover:bg-indigo-500 text-white border-indigo-400 shadow-[0_0_20px_rgba(79,70,229,0.3)]",
                secondary: "bg-zinc-800 hover:bg-zinc-700 text-slate-100 border-zinc-600",
                success: "bg-emerald-600 hover:bg-emerald-500 text-white border-emerald-400 shadow-[0_0_20px_rgba(16,185,129,0.3)]",
                warning: "bg-orange-500 hover:bg-orange-400 text-white border-orange-600 shadow-[0_0_20px_rgba(245,158,11,0.3)]",
                info: "bg-sky-600 hover:bg-sky-500 text-white border-sky-400"
            };

            const linksHtml = links.map(link => {
                const url = res.model ? res.model[link.key] : null;
                if (!url || url === "" || url === "null") return "";
                return `
                    <a href="${url}" target="_blank" class="group flex items-center justify-between p-5 rounded-2xl border transition-all hover:translate-x-1 ${variants[link.variant]}">
                        <div class="flex items-center gap-4">
                            <div class="p-2 bg-white/10 rounded-lg group-hover:scale-110 transition-transform"><i data-lucide="${link.icon}" class="w-6 h-6"></i></div>
                            <span class="font-bold text-[12px] uppercase tracking-wider">${link.label}</span>
                        </div>
                        <i data-lucide="chevron-right" class="w-4 h-4"></i>
                    </a>
                `;
            }).join('');

            resultsContainer.innerHTML = `
                <div class="space-y-12 animate-in fade-in slide-in-from-bottom-8 duration-700">
                    <div class="bg-zinc-900 rounded-[3.5rem] shadow-2xl border border-white/5 overflow-hidden">
                        <div class="grid lg:grid-cols-2">
                            <div class="p-10 md:p-20 flex flex-col justify-center border-b lg:border-b-0 lg:border-r border-white/5">
                                <div class="mb-12">
                                    <span class="text-indigo-500 text-[11px] font-black uppercase tracking-[0.4em] mb-4 block">Ficha Oficial Camy</span>
                                    <h3 class="text-7xl md:text-8xl font-black text-white tracking-tightest leading-none mb-6">${res.client.matricula || '---'}</h3>
                                    <div class="flex gap-2">
                                        <div class="h-1.5 w-20 bg-indigo-600 rounded-full shadow-[0_0_10px_rgba(79,70,229,0.5)]"></div>
                                        <div class="h-1.5 w-6 bg-zinc-800 rounded-full"></div>
                                    </div>
                                </div>
                                <div class="space-y-8">
                                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-8">
                                        <div>
                                            <p class="font-black text-zinc-600 uppercase text-[10px] mb-2 tracking-widest">Titular</p>
                                            <p class="font-black text-zinc-200 text-2xl uppercase">${res.client.nombre || '---'}</p>
                                        </div>
                                        <div>
                                            <p class="font-black text-zinc-600 uppercase text-[10px] mb-2 tracking-widest">VIN / Bastidor</p>
                                            <p class="font-mono font-bold text-zinc-400 text-lg tracking-tighter">${res.client.bastidor || '---'}</p>
                                        </div>
                                    </div>
                                    <div class="bg-black/40 p-8 rounded-3xl border border-white/5">
                                        <p class="text-[10px] font-black text-indigo-500 uppercase mb-3 tracking-widest italic">Unidad Identificada</p>
                                        <p class="font-black text-white text-3xl uppercase tracking-tighter">${res.model?.marca_modelo || res.client.marca_modelo || 'Modelo Desconocido'}</p>
                                    </div>
                                </div>
                            </div>
                            <div class="p-10 md:p-20 bg-black/20 flex flex-col justify-center">
                                <h4 class="text-[12px] font-black text-zinc-500 uppercase tracking-[0.5em] mb-10 flex items-center gap-4">
                                    <i data-lucide="file-code" class="text-indigo-600 w-5 h-5"></i> RECURSOS TÉCNICOS
                                </h4>
                                <div class="grid gap-4">${linksHtml || '<p class="text-zinc-600 italic text-xs">No hay recursos vinculados.</p>'}</div>
                            </div>
                        </div>
                    </div>

                    <div class="grid lg:grid-cols-5 gap-10">
                        <!-- Soporte Técnico -->
                        <div class="lg:col-span-2 bg-zinc-900 rounded-[3rem] p-10 border border-white/5 flex flex-col">
                            <div class="flex items-center gap-5 mb-10">
                                <div class="w-14 h-14 bg-emerald-500 rounded-2xl flex items-center justify-center text-black shadow-[0_0_20px_rgba(16,185,129,0.3)]">
                                    <i data-lucide="message-circle" class="w-7 h-7"></i>
                                </div>
                                <div>
                                    <h4 class="font-black text-lg text-white uppercase tracking-tighter">Soporte Técnico</h4>
                                    <p class="text-[10px] font-bold text-zinc-500 uppercase tracking-widest">Contacto Directo taller</p>
                                </div>
                            </div>
                            <div class="flex-1 flex flex-col space-y-6">
                                <textarea id="support-text" placeholder="ESCRIBA SU DUDA TÉCNICA..." class="flex-1 w-full bg-black/40 border border-white/10 rounded-2xl p-6 text-sm font-bold focus:border-emerald-500 outline-none transition-all placeholder:text-zinc-800 min-h-[180px] uppercase tracking-tighter text-white"></textarea>
                                <button onclick="sendSupportWhatsApp()" class="w-full bg-emerald-600 hover:bg-emerald-500 text-white font-black py-6 rounded-2xl shadow-xl transition-all active:scale-95 text-sm uppercase tracking-widest flex items-center justify-center gap-3">
                                    <i data-lucide="send" class="w-4 h-4"></i> ENVIAR A SOPORTE
                                </button>
                            </div>
                        </div>

                        <!-- Garantía -->
                        <div class="lg:col-span-3 bg-zinc-900 rounded-[3rem] p-10 border border-white/5">
                            <div class="flex items-center gap-5 mb-10">
                                <div class="w-14 h-14 bg-indigo-600 rounded-2xl flex items-center justify-center text-white shadow-[0_0_20px_rgba(79,70,229,0.3)]">
                                    <i data-lucide="shield-alert" class="w-7 h-7"></i>
                                </div>
                                <div>
                                    <h4 class="font-black text-lg text-white uppercase tracking-tighter">Expediente de Garantía</h4>
                                    <p class="text-[10px] font-bold text-zinc-500 uppercase tracking-widest">Tramitación Oficial Posventa</p>
                                </div>
                            </div>
                            <div class="space-y-8">
                                <div class="grid grid-cols-2 gap-6">
                                    <div class="space-y-2">
                                        <label class="text-zinc-600 text-[9px] font-black uppercase tracking-widest ml-4">Pieza / Componente</label>
                                        <input type="text" id="war-pieza" placeholder="EJ: INYECTOR" class="w-full bg-black/40 border border-white/10 rounded-xl py-4 px-6 text-sm font-bold focus:border-indigo-500 outline-none transition-all uppercase text-white" />
                                    </div>
                                    <div class="space-y-2">
                                        <label class="text-zinc-600 text-[9px] font-black uppercase tracking-widest ml-4">Lectura KM</label>
                                        <input type="number" id="war-km" placeholder="0 KM" class="w-full bg-black/40 border border-white/10 rounded-xl py-4 px-6 text-sm font-bold focus:border-indigo-500 outline-none transition-all uppercase text-white" />
                                    </div>
                                </div>
                                <div class="space-y-2">
                                    <label class="text-zinc-600 text-[9px] font-black uppercase tracking-widest ml-4">Análisis del Error</label>
                                    <textarea id="war-error" placeholder="INDIQUE LOS SÍNTOMAS O CÓDIGO DE ERROR..." class="w-full bg-black/40 border border-white/10 rounded-2xl p-6 text-sm font-bold focus:border-indigo-500 outline-none transition-all min-h-[120px] uppercase tracking-tighter text-white"></textarea>
                                </div>
                                <div class="flex flex-col gap-6 pt-4">
                                    <div class="bg-indigo-500/10 border border-indigo-500/30 p-5 rounded-2xl flex items-center gap-5">
                                        <div class="bg-indigo-600 p-2 rounded-lg text-white"><i data-lucide="image-plus" class="w-5 h-5"></i></div>
                                        <p class="text-[11px] font-black text-indigo-300 uppercase tracking-widest leading-relaxed">
                                            IMPORTANTE: Se deben adjuntar las imágenes de evidencia directamente en el chat de WhatsApp una vez enviado este formulario.
                                        </p>
                                    </div>
                                    <button onclick="sendWarrantyWhatsApp()" class="w-full bg-indigo-600 hover:bg-indigo-500 text-white font-black py-6 px-10 rounded-2xl shadow-2xl transition-all active:scale-95 text-sm uppercase tracking-widest flex items-center justify-center gap-4">
                                        <i data-lucide="message-circle" class="w-5 h-5"></i> TRAMITAR POR WHATSAPP
                                    </button>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            `;
            
            lucide.createIcons();
            resultsContainer.scrollIntoView({ behavior: 'smooth' });
        }

        // Envíos WhatsApp
        window.sendSupportWhatsApp = () => {
            const input = document.getElementById('support-text').value;
            if (!input.trim() || !state.result) return;
            const msg = `Hola, consulta técnica:\n*Matrícula:* ${state.result.client.matricula}\n*Modelo:* ${state.result.model?.marca_modelo || 'Desconocido'}\n*Bastidor:* ${state.result.client.bastidor || 'N/A'}\n\n*Duda:* ${input}`;
            window.open(`https://wa.me/${WHATSAPP_NUMBER}?text=${encodeURIComponent(msg)}`, '_blank');
        };

        window.sendWarrantyWhatsApp = () => {
            if (!state.result) return;
            const pieza = document.getElementById('war-pieza').value;
            const km = document.getElementById('war-km').value;
            const error = document.getElementById('war-error').value;

            const msg = `🏁 *GARANTÍA - GRUPO MOTOS CAMY*\n\n*UNIDAD*\n• Matrícula: ${state.result.client.matricula}\n• Modelo: ${state.result.model?.marca_modelo || 'Desconocido'}\n• Bastidor: ${state.result.client.bastidor || 'N/A'}\n\n*REPORTE TÉCNICO*\n• Pieza: ${pieza.toUpperCase()}\n• KM: ${km}\n• Fallo: ${error.toUpperCase()}\n\n⚠️ *AVISO:* Por favor, adjunte las fotos de evidencia ahora en este chat de WhatsApp.`;
            window.open(`https://wa.me/${WHATSAPP_NUMBER}?text=${encodeURIComponent(msg)}`, '_blank');
        };

        function showStatusMessage(text, isError = false) {
            const msg = document.getElementById('global-status');
            msg.innerHTML = `
                <div class="${isError ? 'bg-red-500' : 'bg-emerald-500'} text-white px-8 py-4 rounded-full shadow-2xl font-black uppercase text-xs flex items-center gap-3">
                    <i data-lucide="${isError ? 'alert-circle' : 'check-circle-2'}" class="w-5 h-5"></i> ${text}
                </div>
            `;
            msg.style.display = 'block';
            lucide.createIcons();
            setTimeout(() => { msg.style.display = 'none'; }, 3000);
        }
    </script>

    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;700;900&display=swap');
        body { font-family: 'Inter', sans-serif; }
        .tracking-tightest { letter-spacing: -0.05em; }
        ::-webkit-scrollbar { width: 8px; }
        ::-webkit-scrollbar-track { background: #050505; }
        ::-webkit-scrollbar-thumb { background: #1f2937; border-radius: 10px; }
        ::-webkit-scrollbar-thumb:hover { background: #4f46e5; }
    </style>
</head>
<body class="bg-[#050505] text-slate-200 antialiased">

    <!-- Mensaje de Estado Global -->
    <div id="global-status" class="fixed top-10 left-1/2 -translate-x-1/2 z-[100] hidden"></div>

    <!-- Navbar -->
    <nav class="bg-[#0a0a0a]/80 backdrop-blur-md border-b border-white/5 px-8 py-5 sticky top-0 z-50">
        <div class="max-w-7xl mx-auto flex justify-between items-center">
            <div class="flex items-center gap-4">
                <div class="bg-indigo-600 p-2.5 rounded-xl text-white shadow-[0_0_15px_rgba(79,70,229,0.4)]">
                    <i data-lucide="layout-dashboard" class="w-6 h-6"></i>
                </div>
                <span class="font-black text-xl tracking-tighter text-white uppercase">GRUPO <span class="text-indigo-500">CAMY</span></span>
            </div>
            <div id="status-indicator" class="flex items-center gap-2 text-[10px] font-bold text-slate-500 uppercase tracking-widest">
                <i data-lucide="refresh-cw" class="animate-spin w-4 h-4"></i> CARGANDO SISTEMA
            </div>
        </div>
    </nav>

    <main class="max-w-7xl mx-auto p-4 md:p-10">
        <!-- Header -->
        <section class="mb-20 flex flex-col items-center text-center">
            <h1 class="text-6xl md:text-8xl font-black tracking-tighter text-white leading-none">
                GRUPO MOTOS <span class="text-transparent bg-clip-text bg-gradient-to-r from-indigo-500 to-indigo-700 drop-shadow-[0_0_20px_rgba(79,70,229,0.4)]">CAMY</span>
            </h1>
            <div class="mt-4 flex items-center justify-center gap-4">
                <div class="h-0.5 w-16 bg-gradient-to-r from-transparent to-indigo-500"></div>
                <span class="text-indigo-500 font-black tracking-[0.5em] text-xs uppercase">Premium Technical Service</span>
                <div class="h-0.5 w-16 bg-gradient-to-l from-transparent to-indigo-500"></div>
            </div>

            <div class="mt-12 flex flex-wrap justify-center gap-x-10 gap-y-4 px-6 py-8 border-y border-white/5 bg-zinc-900/20 w-full max-w-4xl rounded-[2rem]">
                <span class="text-white font-black text-lg md:text-xl uppercase tracking-[0.3em] hover:text-indigo-400 transition-all drop-shadow-[0_0_10px_rgba(255,255,255,0.2)]">KEEWAY</span>
                <span class="text-indigo-600 font-bold self-center">|</span>
                <span class="text-white font-black text-lg md:text-xl uppercase tracking-[0.3em] hover:text-indigo-400 transition-all drop-shadow-[0_0_10px_rgba(255,255,255,0.2)]">BENELLI</span>
                <span class="text-indigo-600 font-bold self-center">|</span>
                <span class="text-white font-black text-lg md:text-xl uppercase tracking-[0.3em] hover:text-indigo-400 transition-all drop-shadow-[0_0_10px_rgba(255,255,255,0.2)]">MORBIDELLI</span>
                <span class="text-indigo-600 font-bold self-center">|</span>
                <span class="text-white font-black text-lg md:text-xl uppercase tracking-[0.3em] hover:text-indigo-400 transition-all drop-shadow-[0_0_10px_rgba(255,255,255,0.2)]">BENDA</span>
            </div>
        </section>

        <!-- Buscador -->
        <section class="max-w-4xl mx-auto mb-20 relative">
            <div class="bg-zinc-900/50 rounded-[3rem] p-8 md:p-12 shadow-[0_20px_50px_rgba(0,0,0,0.5)] border border-white/5 relative overflow-visible">
                <div class="relative">
                    <div class="absolute left-8 top-1/2 -translate-y-1/2 flex items-center gap-6">
                        <i data-lucide="search" class="text-indigo-500 w-8 h-8"></i>
                        <div class="w-px h-8 bg-white/10"></div>
                    </div>
                    <input id="search-input" type="text" placeholder="BUSCAR POR MATRÍCULA O NOMBRE..." class="w-full bg-black/40 border border-white/10 rounded-[2rem] py-7 pl-24 pr-10 text-white font-bold text-2xl uppercase tracking-wider focus:ring-4 focus:ring-indigo-500/20 focus:border-indigo-500/50 outline-none transition-all placeholder:text-zinc-700" />
                </div>
                <!-- Sugerencias -->
                <div id="suggestions-box" class="absolute left-0 right-0 mt-4 bg-zinc-900 border border-white/10 rounded-[2rem] overflow-hidden shadow-[0_25px_50px_-12px_rgba(0,0,0,0.8)] z-[100] hidden"></div>
            </div>
        </section>

        <!-- Panel de Datos -->
        <section class="grid lg:grid-cols-3 gap-8 mb-20">
            <div class="lg:col-span-2 bg-zinc-900/30 rounded-[2.5rem] p-10 border border-white/5">
                <div class="flex justify-between items-center mb-10">
                    <div class="flex items-center gap-4">
                        <div class="p-3 bg-indigo-500/10 text-indigo-500 rounded-xl"><i data-lucide="database" class="w-5 h-5"></i></div>
                        <h2 class="text-xs font-black uppercase tracking-[0.3em] text-zinc-500">Gestión de Archivos</h2>
                    </div>
                    <button id="btn-sync" onclick="saveToSystem()" class="text-[10px] font-black text-white bg-indigo-600 hover:bg-indigo-700 px-6 py-3 rounded-xl disabled:opacity-50 uppercase tracking-widest transition-all flex items-center gap-3">
                        <i data-lucide="cloud-upload" class="w-4 h-4"></i> Sincronizar Nube
                    </button>
                </div>
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                    <!-- CSV Clientes -->
                    <div class="relative p-6 bg-black/40 rounded-2xl border border-white/5 group">
                        <div class="flex items-center gap-3 mb-4">
                            <i data-lucide="user" class="text-zinc-600 w-4 h-4"></i>
                            <p class="text-[10px] font-black text-zinc-500 uppercase tracking-widest">CLIENTES</p>
                        </div>
                        <input type="file" accept=".csv" onchange="handleFileUpload(event, 'clients')" class="text-[9px] w-full text-zinc-500 cursor-pointer" />
                        <div id="indicator-clients" class="absolute top-6 right-6 items-center gap-1.5 text-emerald-500 text-[9px] font-black uppercase hidden"><i data-lucide="check-circle-2" class="w-3 h-3"></i> DATOS OK</div>
                    </div>
                    <!-- CSV Modelos -->
                    <div class="relative p-6 bg-black/40 rounded-2xl border border-white/5 group">
                        <div class="flex items-center gap-3 mb-4">
                            <i data-lucide="settings" class="text-zinc-600 w-4 h-4"></i>
                            <p class="text-[10px] font-black text-zinc-500 uppercase tracking-widest">CATÁLOGO TÉCNICO</p>
                        </div>
                        <input type="file" accept=".csv" onchange="handleFileUpload(event, 'models')" class="text-[9px] w-full text-zinc-500 cursor-pointer" />
                        <div id="indicator-models" class="absolute top-6 right-6 items-center gap-1.5 text-emerald-500 text-[9px] font-black uppercase hidden"><i data-lucide="check-circle-2" class="w-3 h-3"></i> DATOS OK</div>
                    </div>
                </div>
            </div>
            <div class="bg-zinc-900/30 rounded-[2.5rem] p-10 border border-white/5 flex flex-col justify-center items-center text-center">
                <div class="w-16 h-16 bg-white/5 rounded-full flex items-center justify-center mb-6">
                    <i data-lucide="shield-check" class="text-indigo-500 w-8 h-8"></i>
                </div>
                <h3 class="text-sm font-black text-white uppercase tracking-widest mb-3">Servidor Seguro</h3>
                <p class="text-xs font-bold text-zinc-500 uppercase tracking-tighter leading-relaxed px-4">Toda la información técnica está cifrada y alojada en los servidores oficiales de Grupo Motos Camy.</p>
            </div>
        </section>

        <!-- Resultados (Dinámico) -->
        <div id="results-container"></div>

        <!-- Footer -->
        <footer class="text-center mt-32 py-20 border-t border-white/5 opacity-30">
            <span class="text-[11px] font-black uppercase tracking-[0.8em] text-zinc-500 italic italic">© 2025 GRUPO MOTOS CAMY - DIVISIÓN TÉCNICA</span>
        </footer>
    </main>
</body>
</html>
