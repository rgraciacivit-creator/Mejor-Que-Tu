# Mejor-Que-Tu
import React, { useState, useEffect } from 'react';
import { Calendar, Thermometer, Users, Sun, CloudRain, Cloud, Snowflake, User, Heart, Baby, Dog, Sparkles, MapPin, Clock, Wallet, AlertCircle, Loader2, Globe, History, Trash2, ChevronDown, ChevronUp } from 'lucide-react';
import { initializeApp } from 'firebase/app';
import { getAuth, signInWithCustomToken, signInAnonymously, onAuthStateChanged } from 'firebase/auth';
import { getFirestore, collection, addDoc, onSnapshot, deleteDoc, doc } from 'firebase/firestore';

// Configuración de Firebase y API
const apiKey = "";
const firebaseConfig = typeof __firebase_config !== 'undefined' ? JSON.parse(__firebase_config) : {};
const app = initializeApp(firebaseConfig);
const auth = getAuth(app);
const db = getFirestore(app);
const appId = typeof __app_id !== 'undefined' ? __app_id : 'default-app-id';

// Diccionario de traducciones
const t = {
  es: {
    title: "Planificador IA", subtitle: "Tu asistente personal de ocio",
    dateLabel: "Fecha del Plan", tempLabel: "Temperatura",
    weatherLabel: "Estado del Clima", companyLabel: "¿Con quién vas?",
    cold: "Frío", mild: "Templado", hot: "Calor",
    btnSuggest: "Sugerir Planes", btnThinking: "Pensando planes...",
    historyTitle: "Historial de Planes", noHistory: "Aún no tienes planes guardados.",
    suggestedPlans: "Planes Sugeridos", budget: "Presupuesto",
    btnSave: "Guardar", btnSaved: "Guardado",
    weather: { soleado: "Soleado", nublado: "Nublado", lluvioso: "Lluvioso", nevado: "Nevado" },
    company: { solo: "Solo", pareja: "Pareja", amigos: "Amigos", familia: "Familia", mascota: "Mascotas" },
    langName: "Español", promptLang: "Español"
  },
  ca: {
    title: "Planificador IA", subtitle: "El teu assistent personal d'oci",
    dateLabel: "Data del Pla", tempLabel: "Temperatura",
    weatherLabel: "Estat del Clima", companyLabel: "Amb qui hi vas?",
    cold: "Fred", mild: "Temperat", hot: "Calor",
    btnSuggest: "Suggerir Plans", btnThinking: "Pensant plans...",
    historyTitle: "Historial de Plans", noHistory: "Encara no tens plans desats.",
    suggestedPlans: "Plans Suggerits", budget: "Pressupost",
    btnSave: "Desar", btnSaved: "Desat",
    weather: { soleado: "Assolellat", nublado: "Ennuvolat", lluvioso: "Plujós", nevado: "Nevat" },
    company: { solo: "Sol", pareja: "Parella", amigos: "Amics", familia: "Família", mascota: "Mascotes" },
    langName: "Català", promptLang: "Catalán"
  },
  en: {
    title: "AI Planner", subtitle: "Your personal leisure assistant",
    dateLabel: "Plan Date", tempLabel: "Temperature",
    weatherLabel: "Weather Condition", companyLabel: "Who are you going with?",
    cold: "Cold", mild: "Mild", hot: "Hot",
    btnSuggest: "Suggest Plans", btnThinking: "Thinking of plans...",
    historyTitle: "Plans History", noHistory: "No saved plans yet.",
    suggestedPlans: "Suggested Plans", budget: "Budget",
    btnSave: "Save", btnSaved: "Saved",
    weather: { soleado: "Sunny", nublado: "Cloudy", lluvioso: "Rainy", nevado: "Snowy" },
    company: { solo: "Alone", pareja: "Couple", amigos: "Friends", familia: "Family", mascota: "Pets" },
    langName: "English", promptLang: "English"
  }
};

export default function App() {
  const [lang, setLang] = useState('es');
  const [date, setDate] = useState(new Date().toISOString().split('T')[0]);
  const [temperature, setTemperature] = useState(20);
  const [weather, setWeather] = useState('soleado');
  const [company, setCompany] = useState('pareja');
  
  const [loading, setLoading] = useState(false);
  const [suggestions, setSuggestions] = useState([]);
  const [error, setError] = useState('');
  
  const [user, setUser] = useState(null);
  const [history, setHistory] = useState([]);
  const [showHistory, setShowHistory] = useState(false);
  const [savedIndices, setSavedIndices] = useState(new Set());

  // Inicializar Autenticación
  useEffect(() => {
    const initAuth = async () => {
      try {
        if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
          await signInWithCustomToken(auth, __initial_auth_token);
        } else {
          await signInAnonymously(auth);
        }
      } catch (err) {
        console.error("Error authenticating:", err);
      }
    };
    initAuth();
    const unsubscribe = onAuthStateChanged(auth, setUser);
    return () => unsubscribe();
  }, []);

  // Cargar Historial
  useEffect(() => {
    if (!user) return;
    const historyRef = collection(db, 'artifacts', appId, 'users', user.uid, 'planHistory');
    
    const unsubscribe = onSnapshot(historyRef, (snapshot) => {
      const historyData = snapshot.docs.map(doc => ({
        id: doc.id,
        ...doc.data()
      }));
      // Ordenar por timestamp descendente en memoria (Regla 2: Sin queries complejas en DB)
      historyData.sort((a, b) => b.timestamp - a.timestamp);
      setHistory(historyData);
    }, (err) => {
      console.error("Error fetching history:", err);
    });

    return () => unsubscribe();
  }, [user]);

  const weatherOptions = [
    { id: 'soleado', icon: Sun },
    { id: 'nublado', icon: Cloud },
    { id: 'lluvioso', icon: CloudRain },
    { id: 'nevado', icon: Snowflake },
  ];

  const companyOptions = [
    { id: 'solo', icon: User },
    { id: 'pareja', icon: Heart },
    { id: 'amigos', icon: Users },
    { id: 'familia', icon: Baby },
    { id: 'mascota', icon: Dog },
  ];

  const generatePlans = async () => {
    setLoading(true);
    setError('');
    setSuggestions([]);
    setShowHistory(false);
    setSavedIndices(new Set());

    const prompt = `Actúa como un planificador de ocio experto. Sugiere 3 planes diferentes y creativos considerando estas condiciones:
    - Fecha: ${date}
    - Temperatura: ${temperature}°C
    - Clima: ${t[lang].weather[weather]}
    - Compañía: ${t[lang].company[company]}
    
    RESPONDE ESTRICTAMENTE EN IDIOMA: ${t[lang].promptLang}.
    Devuelve la respuesta ESTRICTAMENTE en este formato JSON:
    [
      {
        "titulo": "Nombre atractivo del plan",
        "descripcion": "Descripción detallada",
        "duracion": "Ej: 2-3 horas",
        "presupuesto": "Ej: Bajo, Medio, Alto",
        "tipo": "Interior o Exterior"
      }
    ]`;

    try {
      let result = null;
      let retries = 5;
      let delay = 1000;

      for (let i = 0; i < retries; i++) {
        try {
          const response = await fetch(`https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=${apiKey}`, {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({
              contents: [{ parts: [{ text: prompt }] }],
              generationConfig: { responseMimeType: "application/json" }
            })
          });

          if (!response.ok) throw new Error('Error en la API');
          result = await response.json();
          break;
        } catch (err) {
          if (i === retries - 1) throw err;
          await new Promise(res => setTimeout(res, delay));
          delay *= 2;
        }
      }

      if (result?.candidates?.[0]?.content?.parts?.[0]?.text) {
        const parsedPlans = JSON.parse(result.candidates[0].content.parts[0].text);
        setSuggestions(parsedPlans);
      } else {
        throw new Error('Respuesta inválida de la IA');
      }
    } catch (err) {
      setError('Hubo un problema al generar los planes. Por favor, intenta de nuevo más tarde.');
      console.error(err);
    } finally {
      setLoading(false);
    }
  };

  const savePlan = async (plan, index) => {
    if (!user) return;
    try {
      const historyRef = collection(db, 'artifacts', appId, 'users', user.uid, 'planHistory');
      await addDoc(historyRef, {
        dateConfig: date,
        tempConfig: temperature,
        weatherConfig: weather,
        companyConfig: company,
        plan: plan,
        timestamp: Date.now(),
        language: lang
      });
      setSavedIndices(prev => new Set(prev).add(index));
    } catch (err) {
      console.error("Error saving plan:", err);
    }
  };

  const deleteHistoryItem = async (id) => {
    if (!user) return;
    try {
      await deleteDoc(doc(db, 'artifacts', appId, 'users', user.uid, 'planHistory', id));
    } catch (err) {
      console.error("Error deleting document:", err);
    }
  };

  return (
    <div className="min-h-screen bg-stone-100 text-stone-800 font-sans pb-12 selection:bg-amber-200">
      {/* Header */}
      <header className="bg-stone-800 text-stone-100 p-6 shadow-md rounded-b-3xl mb-8 relative">
        <div className="max-w-3xl mx-auto flex flex-col md:flex-row md:items-center justify-between gap-4">
          <div className="flex items-center gap-4">
            <div className="bg-stone-700/50 p-3 rounded-2xl backdrop-blur-sm border border-stone-600">
              <Sparkles className="w-8 h-8 text-amber-400" />
            </div>
            <div>
              <h1 className="text-2xl md:text-3xl font-bold tracking-tight text-amber-50">{t[lang].title}</h1>
              <p className="text-stone-400 text-sm md:text-base">{t[lang].subtitle}</p>
            </div>
          </div>
          
          <div className="flex items-center gap-3 self-end md:self-auto">
            <button 
              onClick={() => setShowHistory(!showHistory)}
              className="flex items-center gap-2 px-4 py-2 bg-stone-700 hover:bg-stone-600 rounded-xl transition-colors text-sm font-medium border border-stone-600"
            >
              <History className="w-4 h-4" />
              <span className="hidden sm:inline">Historial</span>
            </button>
            <div className="relative group">
              <div className="flex items-center gap-2 px-4 py-2 bg-stone-700 hover:bg-stone-600 rounded-xl cursor-pointer transition-colors border border-stone-600">
                <Globe className="w-4 h-4 text-amber-200" />
                <span className="text-sm font-medium uppercase">{lang}</span>
              </div>
              <div className="absolute right-0 top-full mt-2 w-32 bg-stone-800 border border-stone-700 rounded-xl shadow-xl opacity-0 invisible group-hover:opacity-100 group-hover:visible transition-all z-50 overflow-hidden">
                {['es', 'ca', 'en'].map((l) => (
                  <button
                    key={l}
                    onClick={() => setLang(l)}
                    className={`w-full text-left px-4 py-3 text-sm hover:bg-stone-700 transition-colors ${lang === l ? 'text-amber-400 font-bold bg-stone-700/50' : 'text-stone-200'}`}
                  >
                    {t[l].langName}
                  </button>
                ))}
              </div>
            </div>
          </div>
        </div>
      </header>

      <main className="max-w-3xl mx-auto px-4 space-y-8">
        {/* Formulario de Configuración */}
        {!showHistory && (
          <section className="bg-stone-50 rounded-3xl p-6 md:p-8 shadow-sm border border-stone-200 space-y-8">
            
            {/* Fecha */}
            <div className="space-y-3">
              <label className="flex items-center gap-2 text-sm font-bold text-stone-600 uppercase tracking-wider">
                <Calendar className="w-4 h-4 text-amber-700" /> {t[lang].dateLabel}
              </label>
              <input 
                type="date" 
                value={date}
                onChange={(e) => setDate(e.target.value)}
                className="w-full bg-white border border-stone-300 rounded-xl p-4 text-lg focus:ring-2 focus:ring-amber-500 focus:border-amber-500 outline-none transition-all shadow-sm"
              />
            </div>

            <hr className="border-stone-200" />

            {/* Temperatura y Clima */}
            <div className="grid grid-cols-1 md:grid-cols-2 gap-8">
              <div className="space-y-4">
                <label className="flex items-center justify-between text-sm font-bold text-stone-600 uppercase tracking-wider">
                  <span className="flex items-center gap-2"><Thermometer className="w-4 h-4 text-amber-700" /> {t[lang].tempLabel}</span>
                  <span className="text-stone-800 font-bold text-lg bg-amber-100 px-3 py-1 rounded-lg">{temperature}°C</span>
                </label>
                <input 
                  type="range" 
                  min="-10" 
                  max="45" 
                  value={temperature}
                  onChange={(e) => setTemperature(e.target.value)}
                  className="w-full accent-amber-700 h-2 bg-stone-200 rounded-lg appearance-none cursor-pointer"
                />
                <div className="flex justify-between text-xs text-stone-500 font-medium px-1">
                  <span>{t[lang].cold}</span>
                  <span>{t[lang].mild}</span>
                  <span>{t[lang].hot}</span>
                </div>
              </div>

              <div className="space-y-3">
                <label className="flex items-center gap-2 text-sm font-bold text-stone-600 uppercase tracking-wider">
                  <Sun className="w-4 h-4 text-amber-700" /> {t[lang].weatherLabel}
                </label>
                <div className="grid grid-cols-2 gap-2">
                  {weatherOptions.map((opt) => (
                    <button
                      key={opt.id}
                      onClick={() => setWeather(opt.id)}
                      className={`flex items-center justify-center gap-2 p-3 rounded-xl border text-sm font-medium transition-all ${
                        weather === opt.id 
                          ? 'bg-amber-100 border-amber-300 text-amber-900 shadow-inner' 
                          : 'bg-white border-stone-200 text-stone-600 hover:bg-stone-100'
                      }`}
                    >
                      <opt.icon className="w-4 h-4" />
                      {t[lang].weather[opt.id]}
                    </button>
                  ))}
                </div>
              </div>
            </div>

            <hr className="border-stone-200" />

            {/* Compañía */}
            <div className="space-y-3">
              <label className="flex items-center gap-2 text-sm font-bold text-stone-600 uppercase tracking-wider">
                <Users className="w-4 h-4 text-amber-700" /> {t[lang].companyLabel}
              </label>
              <div className="flex flex-wrap gap-3">
                {companyOptions.map((opt) => (
                  <button
                    key={opt.id}
                    onClick={() => setCompany(opt.id)}
                    className={`flex-1 min-w-[100px] flex flex-col items-center gap-2 p-4 rounded-2xl border transition-all ${
                      company === opt.id 
                        ? 'bg-stone-800 border-stone-800 text-amber-100 shadow-md transform scale-[1.02]' 
                        : 'bg-white border-stone-200 text-stone-600 hover:border-amber-300 hover:bg-amber-50'
                    }`}
                  >
                    <opt.icon className="w-6 h-6" />
                    <span className="text-sm font-medium">{t[lang].company[opt.id]}</span>
                  </button>
                ))}
              </div>
            </div>

            {/* Botón de Generar */}
            <div className="pt-4">
              <button
                onClick={generatePlans}
                disabled={loading}
                className="w-full bg-amber-700 hover:bg-amber-800 text-white font-bold text-lg p-5 rounded-2xl shadow-lg shadow-amber-900/20 transition-all flex items-center justify-center gap-3 disabled:opacity-70 disabled:cursor-not-allowed border border-amber-900/50"
              >
                {loading ? (
                  <>
                    <Loader2 className="w-6 h-6 animate-spin" />
                    {t[lang].btnThinking}
                  </>
                ) : (
                  <>
                    <Sparkles className="w-6 h-6 text-amber-200" />
                    {t[lang].btnSuggest}
                  </>
                )}
              </button>
            </div>
          </section>
        )}

        {/* Mensaje de Error */}
        {error && !showHistory && (
          <div className="bg-red-50 border border-red-200 text-red-700 p-4 rounded-2xl flex items-center gap-3">
            <AlertCircle className="w-6 h-6 flex-shrink-0" />
            <p>{error}</p>
          </div>
        )}

        {/* Resultados Actuales */}
        {suggestions.length > 0 && !showHistory && (
          <section className="space-y-6 animate-in fade-in slide-in-from-bottom-4 duration-500">
            <h2 className="text-2xl font-bold text-stone-800 px-2 flex items-center gap-2">
              <MapPin className="text-amber-700" /> 
              {t[lang].suggestedPlans}
            </h2>
            
            <div className="grid gap-6">
              {suggestions.map((plan, index) => (
                <div key={index} className="bg-white rounded-3xl p-6 shadow-sm border border-stone-200 hover:shadow-md transition-shadow relative overflow-hidden group">
                  <div className="absolute top-0 left-0 w-2 h-full bg-amber-500 group-hover:bg-amber-600 transition-colors"></div>
                  
                  <div className="flex justify-between items-start mb-4">
                    <h3 className="text-xl font-bold text-stone-800 pr-4">{plan.titulo}</h3>
                    <span className="bg-stone-100 text-stone-700 border border-stone-200 text-xs font-bold px-3 py-1 rounded-full whitespace-nowrap">
                      {plan.tipo}
                    </span>
                  </div>
                  
                  <p className="text-stone-600 mb-6 leading-relaxed">
                    {plan.descripcion}
                  </p>
                  
                  <div className="flex flex-wrap gap-4 text-sm font-medium text-stone-500 bg-stone-50 p-4 rounded-2xl border border-stone-100">
                    <div className="flex items-center gap-1.5">
                      <Clock className="w-4 h-4 text-amber-700" />
                      {plan.duracion}
                    </div>
                    <div className="flex items-center gap-1.5">
                      <Wallet className="w-4 h-4 text-amber-700" />
                      {t[lang].budget}: {plan.presupuesto}
                    </div>
                    
                    <div className="flex-1 flex justify-end">
                      <button
                        onClick={() => savePlan(plan, index)}
                        disabled={savedIndices.has(index)}
                        className={`flex items-center gap-2 px-4 py-1.5 rounded-xl font-bold text-xs transition-all ${
                          savedIndices.has(index) 
                            ? 'bg-emerald-100 text-emerald-700 cursor-not-allowed' 
                            : 'bg-amber-100 hover:bg-amber-200 text-amber-800'
                        }`}
                      >
                        <Heart className={`w-4 h-4 ${savedIndices.has(index) ? 'fill-emerald-700' : ''}`} />
                        {savedIndices.has(index) ? t[lang].btnSaved : t[lang].btnSave}
                      </button>
                    </div>
                  </div>
                </div>
              ))}
            </div>
          </section>
        )}

        {/* Vista de Historial */}
        {showHistory && (
          <section className="space-y-6 animate-in fade-in slide-in-from-top-4 duration-300">
            <div className="flex items-center justify-between px-2">
              <h2 className="text-2xl font-bold text-stone-800 flex items-center gap-2">
                <History className="text-amber-700" /> 
                {t[lang].historyTitle}
              </h2>
            </div>

            {history.length === 0 ? (
              <div className="bg-stone-50 border border-stone-200 rounded-3xl p-12 text-center text-stone-500">
                <History className="w-12 h-12 mx-auto mb-4 text-stone-300" />
                <p className="text-lg">{t[lang].noHistory}</p>
              </div>
            ) : (
              <div className="grid gap-4">
                {history.map((item) => (
                  <div key={item.id} className="bg-white border border-stone-200 rounded-2xl p-5 shadow-sm">
                    <div className="flex justify-between items-start mb-4">
                      <div>
                        <div className="flex gap-2 items-center text-sm font-bold text-stone-500 mb-2 uppercase tracking-wide">
                          <span>{item.dateConfig}</span>
                          <span>•</span>
                          <span className="flex items-center gap-1"><Thermometer className="w-3 h-3"/> {item.tempConfig}°C</span>
                        </div>
                        <div className="flex gap-2">
                           <span className="bg-amber-100 text-amber-800 text-xs font-bold px-2 py-1 rounded-md">{t[lang].weather[item.weatherConfig] || item.weatherConfig}</span>
                           <span className="bg-stone-100 text-stone-700 text-xs font-bold px-2 py-1 rounded-md">{t[lang].company[item.companyConfig] || item.companyConfig}</span>
                        </div>
                      </div>
                      <button 
                        onClick={() => deleteHistoryItem(item.id)}
                        className="p-2 text-stone-400 hover:text-red-500 hover:bg-red-50 rounded-xl transition-colors"
                        title="Eliminar"
                      >
                        <Trash2 className="w-5 h-5" />
                      </button>
                    </div>
                    <div className="space-y-3 mt-4 pt-4 border-t border-stone-100">
                      {item.plan ? (
                        <div className="text-sm text-stone-700">
                          <span className="font-bold text-amber-700 block mb-1">{item.plan.titulo}</span>
                          <span className="font-medium text-stone-500">{item.plan.descripcion}</span>
                        </div>
                      ) : (
                        item.plans?.map((p, idx) => (
                          <div key={idx} className="flex gap-2 text-sm text-stone-700">
                            <span className="font-bold text-amber-700">{idx + 1}.</span>
                            <span className="font-medium">{p.titulo}</span>
                          </div>
                        ))
                      )}
                    </div>
                  </div>
                ))}
              </div>
            )}
          </section>
        )}
      </main>
    </div>
  );
}



