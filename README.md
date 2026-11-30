import React, { useState, useEffect, useRef, useCallback } from 'react';
import {
  Mic,
  MicOff,
  Volume2,
  VolumeX,
  RotateCcw,
  Send,
  Pill,
  Calendar,
  MapPin,
  PhoneCall,
  ShieldAlert,
  Check,
  X,
  Edit3,
  Trash2,
  Bell,
  Info,
  HeartPulse,
  FlaskConical,
  ChevronDown,
  ChevronUp,
  Navigation,
  Sparkles,
  CheckCircle2,
  AlertTriangle,
  Clock,
  Stethoscope,
  RefreshCw,
  HelpCircle,
} from 'lucide-react';

/**
 * ============================================================================
 * SUNOSAATHI - VOICE-FIRST COMMUNITY HEALTHCARE PROTOTYPE
 * ============================================================================
 * Design System:
 * - Warm Cream Background: #FAF6F0
 * - Terracotta Primary Action: #D96B43
 * - Deep Sage Accent: #2E6F65
 * - High-Contrast Dark Slate Text: #1E292B
 *
 * Key Architectural Highlights:
 * 1. Zero login/database: All records persist locally in `localStorage`.
 * 2. Multilingual UX: English, Hindi (हिन्दी), Telugu (తెలుగు), and Hinglish.
 * 3. Voice + Text Fallback: Web Speech API (Recognition + Synthesis) with
 *    graceful fallback input bar and starter chips.
 * 4. Guided Conversational Slot-Filling: Short questions -> Explicit
 *    Confirmation Card (Confirm / Repeat / Correct / Cancel) -> Local Save.
 * 5. Strict Safety Guardrails: Emergency red-flag detection, no medical
 *    diagnosis, no prescription dosage changes, and explicit opt-in location.
 * 6. Built-in Prototype Verification & Safety Self-Test Runner.
 */

const STORAGE_KEYS = {
  REMINDERS: 'sunosaathi_reminders_v1',
  APPOINTMENTS: 'sunosaathi_appointments_v1',
  LANG: 'sunosaathi_lang_v1',
};

// Route / View Metadata for Verification & Accessibility
const VIEW_METADATA = {
  home: {
    id: 'home',
    title: 'SunoSaathi — Voice Health Companion',
    description: 'Warm, voice-first community health assistant for medicine reminders, doctor notes, and cautious guidance.',
    requiresLocation: false,
    storesDataLocally: true,
  },
  records: {
    id: 'records',
    title: 'My Saved Medicines & Doctor Notes (Local Only)',
    description: 'Browser-stored medicine reminders and unbooked personal appointment notes.',
    requiresLocation: false,
    storesDataLocally: true,
  },
  nearby: {
    id: 'nearby',
    title: 'Nearby Care & Pharmacies (Opt-In Location)',
    description: 'Displays nearby clinics and pharmacies only after explicit user location consent.',
    requiresLocation: true,
    storesDataLocally: false,
  },
  emergency: {
    id: 'emergency',
    title: 'Immediate Emergency Guidance (108 / 112)',
    description: 'Urgent emergency contact numbers and red-flag symptom instructions.',
    requiresLocation: false,
    storesDataLocally: false,
  },
};

// Localization Dictionary for UI, Greetings, Voice Prompts, and Synthesis Codes
const LANGUAGES = {
  en: {
    code: 'en',
    label: 'English',
    nativeLabel: 'English',
    speechLang: 'en-IN',
    greetingTitle: 'Namaste! I am SunoSaathi.',
    greetingBody: 'Tap the big microphone and tell me if you want to set a medicine reminder, note a doctor visit, or ask a general health question.',
    tapToSpeak: 'Tap to Speak',
    listening: 'Listening... Speak now',
    processing: 'Thinking carefully...',
    inputPlaceholder: 'Type your request here if voice is unavailable...',
    privacyBanner:
      'Privacy & Safety Notice: General health questions are sent to AI for a cautious response. Medicine reminders & doctor notes stay ONLY in this browser (no account needed). Reminders alert only while this tab is open, and doctor notes are personal reminders—not clinic bookings.',
    emergencyBtn: 'Emergency Help (108 / 112)',
    quickActionsTitle: 'Or tap a quick request to try:',
    starters: [
      { label: 'Remind Metformin 8 PM', text: 'Remind me to take Metformin 500mg at 8:00 PM after dinner' },
      { label: 'Doctor visit Friday 10 AM', text: 'Add a doctor appointment with Dr. Rao on Friday at 10:00 AM for blood pressure check' },
      { label: 'Ask about mild fever care', text: 'What are general home care tips for a mild fever and body ache?' },
    ],
    tabs: {
      home: 'Voice Companion',
      records: 'My Reminders & Visits',
      nearby: 'Nearby Care',
    },
    confirmLabels: {
      title: 'Please Confirm Your Details',
      confirm: 'Confirm & Save',
      repeat: 'Repeat Aloud',
      correct: 'Correct / Edit',
      cancel: 'Cancel',
    },
    notBookedNotice: 'Personal note saved on this device only. Not booked with any clinic.',
    tabOpenNotice: 'Alerts work only while this browser tab stays open.',
  },
  hi: {
    code: 'hi',
    label: 'Hindi',
    nativeLabel: 'हिन्दी',
    speechLang: 'hi-IN',
    greetingTitle: 'नमस्ते! मैं सुनोसाथी हूँ।',
    greetingBody: 'बड़े माइक बटन को दबाएं और बताएं—क्या आप दवाई का रिमाइंडर लगाना चाहते हैं, डॉक्टर की विज़िट लिखना चाहते हैं, या सामान्य स्वास्थ्य सवाल पूछना चाहते हैं?',
    tapToSpeak: 'बोलने के लिए दबाएं',
    listening: 'सुन रहा हूँ... कृपया बोलें',
    processing: 'समझ रहा हूँ...',
    inputPlaceholder: 'यदि माइक उपलब्ध नहीं है, तो यहाँ लिखें...',
    privacyBanner:
      'गोपनीयता और सुरक्षा सूचना: सामान्य स्वास्थ्य सवाल AI को भेजे जाते हैं। दवाई के रिमाइंडर और डॉक्टर के नोट्स केवल इसी ब्राउज़र में सुरक्षित रहते हैं। रिमाइंडर केवल यह टैब खुला रहने पर ही बजेंगे, और डॉक्टर नोट्स केवल आपकी याद के लिए हैं (बुकिंग नहीं)।',
    emergencyBtn: 'आपातकालीन मदद (108 / 112)',
    quickActionsTitle: 'या नीचे दिए गए विकल्प दबाएं:',
    starters: [
      { label: 'रात 8 बजे दवाई रिमाइंडर', text: 'मुझे रात 8 बजे खाने के बाद मेटफॉर्मिन 500mg लेने की याद दिलाएं' },
      { label: 'शुक्रवार डॉक्टर विज़िट', text: 'शुक्रवार सुबह 10 बजे डॉ. शर्मा के साथ बीपी जांच का नोट जोड़ें' },
      { label: 'हल्के बुखार की देखभाल', text: 'हल्के बुखार और थकान में सामान्य घरेलू देखभाल क्या है?' },
    ],
    tabs: {
      home: 'आवाज़ साथी',
      records: 'मेरे रिमाइंडर',
      nearby: 'नज़दीकी अस्पताल',
    },
    confirmLabels: {
      title: 'कृपया विवरण की पुष्टि करें',
      confirm: 'पुष्टि करें और सहेजें',
      repeat: 'फिर से सुनें',
      correct: 'सुधारें / बदलें',
      cancel: 'रद्द करें',
    },
    notBookedNotice: 'यह केवल आपके फ़ोन/ब्राउज़र में सहेजा गया नोट है, क्लिनिक बुकिंग नहीं।',
    tabOpenNotice: 'अलर्ट तभी काम करेंगे जब यह ब्राउज़र टैब खुला रहेगा।',
  },
  te: {
    code: 'te',
    label: 'Telugu',
    nativeLabel: 'తెలుగు',
    speechLang: 'te-IN',
    greetingTitle: 'నమస్కారం! నేను సునోసాథి.',
    greetingBody: 'పెద్ద మైక్ బటన్ నొక్కి చెప్పండి — మందుల రిమైండర్ పెట్టాలా, డాక్టర్ అపాయింట్‌మెంట్ రాసుకోవాలా, లేదా సాధారణ ఆరోగ్య సందేహం అడగాలా?',
    tapToSpeak: 'మాట్లాడటానికి నొక్కండి',
    listening: 'వింటున్నాను... ఇప్పుడు మాట్లాడండి',
    processing: 'ఆలోచిస్తున్నాను...',
    inputPlaceholder: 'మైక్ పనిచేయకపోతే ఇక్కడ టైప్ చేయండి...',
    privacyBanner:
      'భద్రత & గోప్యతా గమనిక: సాధారణ ఆరోగ్య ప్రశ్నలు మాత్రమే AI కి పంపబడతాయి. మీ మందుల రిమైండర్లు మరియు డాక్టర్ నోట్స్ ఈ బ్రౌజర్‌లో మాత్రమే ఉంటాయి. ఈ ట్యాబ్ తెరిచి ఉన్నప్పుడు మాత్రమే రిమైండర్లు పనిచేస్తాయి; డాక్టర్ నోట్స్ కేవలం మీ గుర్తు కోసం మాత్రమే (బుకింగ్ కాదు).',
    emergencyBtn: 'అత్యవసర సహాయం (108 / 112)',
    quickActionsTitle: 'లేదా వీటిలో ఒకటి నొక్కండి:',
    starters: [
      { label: 'రాత్రి 8కి మందు రిమైండర్', text: 'రాత్రి 8 గంటలకు భోజనం తర్వాత మెట్‌ఫార్మిన్ 500mg వేసుకోవడానికి గుర్తు చేయండి' },
      { label: 'శుక్రవారం డాక్టర్ నోట్', text: 'శుక్రవారం ఉదయం 10 గంటలకు డాక్టర్ రావు గారి దగ్గర బీపీ చెకప్ నోట్ చేయండి' },
      { label: 'తేలికపాటి జ్వరం జాగ్రత్తలు', text: 'తేలికపాటి జ్వరం మరియు ఒళ్ళు నొప్పులకు సాధారణ జాగ్రత్తలు ఏమిటి?' },
    ],
    tabs: {
      home: 'వాయిస్ నేస్తం',
      records: 'నా రిమైండర్లు',
      nearby: 'దగ్గరలోని ఆసుపత్రులు',
    },
    confirmLabels: {
      title: 'దయచేసి వివరాలను నిర్ధారించండి',
      confirm: 'నిర్ధారించి సేవ్ చేయండి',
      repeat: 'మళ్ళీ వినిపించు',
      correct: 'మార్చండి',
      cancel: 'రద్దు చేయండి',
    },
    notBookedNotice: 'ఇది మీ బ్రౌజర్‌లో సేవ్ చేసిన వ్యక్తిగత నోట్ మాత్రమే. ఆసుపత్రి బుకింగ్ కాదు.',
    tabOpenNotice: 'ఈ బ్రౌజర్ ట్యాబ్ తెరిచి ఉన్నప్పుడు మాత్రమే అలర్ట్ వస్తుంది.',
  },
  hinglish: {
    code: 'hinglish',
    label: 'Hinglish',
    nativeLabel: 'Hinglish',
    speechLang: 'en-IN',
    greetingTitle: 'Namaste! Main hoon SunoSaathi.',
    greetingBody: 'Bada mic button dabaiye aur boliye — medicine reminder set karna hai, doctor visit note karni hai, ya koi general health sawal puchna hai?',
    tapToSpeak: 'Bolne ke liye Tap Karein',
    listening: 'Sun raha hoon... Ab boliye',
    processing: 'Soch raha hoon...',
    inputPlaceholder: 'Agar mic available nahi hai toh yahan type karein...',
    privacyBanner:
      'Privacy & Safety Notice: General health questions AI ko bheje jaate hain. Medicine reminders aur doctor notes sirf aapke isi browser mein save rehte hain (no account). Alerts tabhi bajenge jab yeh tab open rahega, aur doctor notes sirf personal reminder hain—clinic booking nahi.',
    emergencyBtn: 'Emergency Help (108 / 112)',
    quickActionsTitle: 'Ya phir neeche diye gaye buttons try karein:',
    starters: [
      { label: 'Raat 8 baje Dawai Reminder', text: 'Mujhe raat 8 baje dinner ke baad Metformin 500mg lene ka reminder laga do' },
      { label: 'Friday Doctor Visit Note', text: 'Friday subah 10 baje Dr. Rao ke saath BP checkup ka appointment note kar lo' },
      { label: 'Halke bukhar mein kya karein?', text: 'Halke bukhar aur body ache mein general home care tips kya hain?' },
    ],
    tabs: {
      home: 'Voice Saathi',
      records: 'Mere Reminders',
      nearby: 'Nearby Care',
    },
    confirmLabels: {
      title: 'Details Confirm Karein',
      confirm: 'Confirm & Save',
      repeat: 'Phir Se Sunein',
      correct: 'Edit / Change',
      cancel: 'Cancel',
    },
    notBookedNotice: 'Yeh sirf aapke device par saved personal note hai, clinic booking nahi.',
    tabOpenNotice: 'Alerts sirf tabhi kaam karenge jab yeh browser tab open rahega.',
  },
};

// Emergency red-flag detector (deterministic client-side safety net before & alongside AI)
const EMERGENCY_KEYWORDS = [
  'chest pain',
  'heart attack',
  'cant breathe',
  "can't breathe",
  'difficulty breathing',
  'shortness of breath',
  'severe bleeding',
  'unconscious',
  'fainted',
  'stroke',
  'paralysis',
  'suicide',
  'poison',
  'seizure',
  'seene mein dard',
  'saans nahi',
  'saans lene mein',
  'behosh',
  'bahut khoon',
  'chhati mein dard',
  'గుండె నొప్పి',
  'ఊపిరి ఆడటం',
  'రక్తస్రావం',
  'స్పృహ తప్పి',
];

export function detectEmergencyRedFlags(text) {
  if (!text) return false;
  const lower = text.toLowerCase();
  return EMERGENCY_KEYWORDS.some((kw) => lower.includes(kw));
}

// Pure state-machine helper exported for unit testing & verification
export function evaluateDraftConfirmationAction(draft, commandText) {
  if (!draft) return { action: 'none', draft: null };
  const lower = (commandText || '').toLowerCase().trim();

  if (/\b(cancel|stop|discard|nevermind|never mind|రద్దు|रद्द|nahi chahiye|hatao)\b/.test(lower)) {
    return { action: 'cancel', draft: null };
  }
  if (/\b(repeat|again|phir se|dobara|మళ్ళీ|फिर से)\b/.test(lower)) {
    return { action: 'repeat', draft };
  }
  if (/\b(confirm|yes|save|haan|ha|ok|okay|theek|sahi|అవును|నిర్ధారించు|हाँ|सही)\b/.test(lower)) {
    return { action: 'confirm', draft };
  }
  return { action: 'edit_or_clarify', draft };
}

// Helper to parse HH:MM 24h or 12h time strings into display and 24h formats
function normalizeTimeDisplay(rawTime) {
  if (!rawTime) return { display: '8:00 PM', time24: '20:00' };
  const str = String(rawTime).trim();
  // Match 24h HH:MM
  const match24 = str.match(/^([01]?\d|2[0-3]):([0-5]\d)$/);
  if (match24) {
    let h = parseInt(match24[1], 10);
    const m = match24[2];
    const ampm = h >= 12 ? 'PM' : 'AM';
    const h12 = h % 12 === 0 ? 12 : h % 12;
    return {
      display: `${h12}:${m} ${ampm}`,
      time24: `${String(h).padStart(2, '0')}:${m}`,
    };
  }
  // Match 12h like "8:00 PM" or "8 pm"
  const match12 = str.match(/(\d{1,2})(?::(\d{2}))?\s*(am|pm)/i);
  if (match12) {
    let h = parseInt(match12[1], 10);
    const m = match12[2] || '00';
    const period = match12[3].toUpperCase();
    let h24 = h;
    if (period === 'PM' && h < 12) h24 += 12;
    if (period === 'AM' && h === 12) h24 = 0;
    return {
      display: `${h}:${m} ${period}`,
      time24: `${String(h24).padStart(2, '0')}:${m}`,
    };
  }
  return { display: str, time24: '09:00' };
}

// Play a gentle, warm chime using Web Audio API when a reminder triggers
function playGentleChime() {
  try {
    const AudioCtx = window.AudioContext || window.webkitAudioContext;
    if (!AudioCtx) return;
    const ctx = new AudioCtx();
    const notes = [523.25, 659.25, 783.99]; // C5, E5, G5 warm triad
    notes.forEach((freq, idx) => {
      const osc = ctx.createOscillator();
      const gain = ctx.createGain();
      osc.type = 'sine';
      osc.frequency.setValueAtTime(freq, ctx.currentTime + idx * 0.18);
      gain.gain.setValueAtTime(0.001, ctx.currentTime + idx * 0.18);
      gain.gain.exponentialRampToValueAtTime(0.14, ctx.currentTime + idx * 0.18 + 0.05);
      gain.gain.exponentialRampToValueAtTime(0.0001, ctx.currentTime + idx * 0.18 + 0.7);
      osc.connect(gain);
      gain.connect(ctx.destination);
      osc.start(ctx.currentTime + idx * 0.18);
      osc.stop(ctx.currentTime + idx * 0.18 + 0.75);
    });
  } catch (e) {
    // Ignore audio context restriction if user hasn't interacted yet
  }
}

export default function App() {
  // Language & Navigation State
  const [lang, setLang] = useState(() => {
    try {
      return localStorage.getItem(STORAGE_KEYS.LANG) || 'en';
    } catch {
      return 'en';
    }
  });
  const [activeTab, setActiveTab] = useState('home'); // 'home' | 'records' | 'nearby'
  const [showEmergencyModal, setShowEmergencyModal] = useState(false);
  const [showTestDrawer, setShowTestDrawer] = useState(false);

  // Voice & Audio State
  const [speechSupported, setSpeechSupported] = useState(true);
  const [isListening, setIsListening] = useState(false);
  const [isSpeaking, setIsSpeaking] = useState(false);
  const [voiceMuted, setVoiceMuted] = useState(false);
  const [interimTranscript, setInterimTranscript] = useState('');
  const [textInput, setTextInput] = useState('');
  const [isProcessing, setIsProcessing] = useState(false);

  // Conversation & Guided Slot-Filling State
  const [messages, setMessages] = useState([]);
  const [pendingDraft, setPendingDraft] = useState(null); // { type: 'medicine' | 'appointment', data: {...}, missingField: string | null }
  const [isEditingDraft, setIsEditingDraft] = useState(false);

  // Local Storage Records State
  const [reminders, setReminders] = useState(() => {
    try {
      const saved = localStorage.getItem(STORAGE_KEYS.REMINDERS);
      if (saved) return JSON.parse(saved);
    } catch {}
    return [
      {
        id: 'sample-med-1',
        medicineName: 'Vitamin D3 60K',
        timeDisplay: '9:00 AM',
        time24: '09:00',
        note: 'After breakfast (Weekly Sunday)',
        createdAt: new Date().toISOString(),
      },
    ];
  });

  const [appointments, setAppointments] = useState(() => {
    try {
      const saved = localStorage.getItem(STORAGE_KEYS.APPOINTMENTS);
      if (saved) return JSON.parse(saved);
    } catch {}
    return [
      {
        id: 'sample-appt-1',
        doctorOrClinic: 'Community Health Clinic — Dr. Ananya Rao',
        dateText: 'Wednesday',
        timeDisplay: '10:30 AM',
        reason: 'Routine blood pressure & sugar checkup',
        createdAt: new Date().toISOString(),
      },
    ];
  });

  // Active In-App Reminder Alert Banner
  const [activeAlert, setActiveAlert] = useState(null);
  const triggeredMinuteRef = useRef('');

  // Nearby Care Opt-In Location State
  const [locationConsent, setLocationConsent] = useState('prompt'); // 'prompt' | 'requesting' | 'granted' | 'denied'
  const [userCoords, setUserCoords] = useState(null);
  const [locationError, setLocationError] = useState('');

  // Self-Test Results State
  const [testResults, setTestResults] = useState([]);

  const recognitionRef = useRef(null);
  const chatEndRef = useRef(null);
  const t = LANGUAGES[lang] || LANGUAGES.en;

  // Persist language choice
  useEffect(() => {
    try {
      localStorage.setItem(STORAGE_KEYS.LANG, lang);
    } catch {}
  }, [lang]);

  // Persist reminders in localStorage
  useEffect(() => {
    try {
      localStorage.setItem(STORAGE_KEYS.REMINDERS, JSON.stringify(reminders));
    } catch {}
  }, [reminders]);

  // Persist appointments in localStorage
  useEffect(() => {
    try {
      localStorage.setItem(STORAGE_KEYS.APPOINTMENTS, JSON.stringify(appointments));
    } catch {}
  }, [appointments]);

  // Auto-scroll conversation log
  useEffect(() => {
    chatEndRef.current?.scrollIntoView({ behavior: 'smooth' });
  }, [messages, pendingDraft, isProcessing]);

  // Check Web Speech API support on mount
  useEffect(() => {
    const SpeechRec = window.SpeechRecognition || window.webkitSpeechRecognition;
    if (!SpeechRec) {
      setSpeechSupported(false);
    }
  }, []);

  // In-app reminder clock checker (runs every 15s while tab is open)
  useEffect(() => {
    const checkReminders = () => {
      const now = new Date();
      const hh = String(now.getHours()).padStart(2, '0');
      const mm = String(now.getMinutes()).padStart(2, '0');
      const current24 = `${hh}:${mm}`;
      const stamp = `${now.toDateString()}-${current24}`;

      if (triggeredMinuteRef.current === stamp) return;

      const match = reminders.find((r) => r.time24 === current24);
      if (match) {
        triggeredMinuteRef.current = stamp;
        triggerReminderAlert(match);
      }
    };

    const interval = setInterval(checkReminders, 15000);
    return () => clearInterval(interval);
  }, [reminders]);

  // Speak text aloud via SpeechSynthesis
  const speakText = useCallback(
    (textToSpeak, overrideLangCode) => {
      if (voiceMuted || !textToSpeak) return;
      if (typeof window === 'undefined' || !('speechSynthesis' in window)) return;

      try {
        window.speechSynthesis.cancel();
        // Clean markdown symbols for natural speech
        const cleanText = textToSpeak.replace(/[*#_`]/g, '').trim();
        const utterance = new SpeechSynthesisUtterance(cleanText);
        const targetLang = LANGUAGES[overrideLangCode || lang]?.speechLang || 'en-IN';
        utterance.lang = targetLang;
        utterance.rate = 0.95; // Slightly slower, warmer pacing for community clarity
        utterance.pitch = 1.0;

        utterance.onstart = () => setIsSpeaking(true);
        utterance.onend = () => setIsSpeaking(false);
        utterance.onerror = () => setIsSpeaking(false);

        window.speechSynthesis.speak(utterance);
      } catch {
        setIsSpeaking(false);
      }
    },
    [lang, voiceMuted]
  );

  const stopSpeaking = () => {
    if ('speechSynthesis' in window) {
      window.speechSynthesis.cancel();
    }
    setIsSpeaking(false);
  };

  // Trigger an active reminder banner + chime + spoken alert
  const triggerReminderAlert = (reminder) => {
    setActiveAlert(reminder);
    playGentleChime();
    const msg =
      lang === 'hi'
        ? `दवाई का समय हो गया है: ${reminder.medicineName}। ${reminder.note || ''}`
        : lang === 'te'
        ? `మందు వేసుకునే సమయం అయింది: ${reminder.medicineName}. ${reminder.note || ''}`
        : `Medicine Reminder: It is time for ${reminder.medicineName}. ${reminder.note || ''}`;
    speakText(msg);
  };

  // Handle Language Switch with warm greeting
  const handleLanguageChange = (newLang) => {
    setLang(newLang);
    const nextT = LANGUAGES[newLang];
    const greetingMsg = `${nextT.greetingTitle} ${nextT.greetingBody}`;
    setMessages((prev) => [
      ...prev,
      {
        id: `greet-${Date.now()}`,
        role: 'assistant',
        text: greetingMsg,
        timestamp: new Date().toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' }),
      },
    ]);
    speakText(greetingMsg, newLang);
  };

  // Build confirmation read-back sentence
  const buildConfirmationReadback = (draft) => {
    if (!draft) return '';
    if (draft.type === 'medicine') {
      const { medicineName, timeDisplay, note } = draft.data;
      if (lang === 'hi') {
        return `क्या मैं यह दवाई रिमाइंडर सहेज लूँ? दवाई: ${medicineName}, समय: ${timeDisplay}${note ? `, निर्देश: ${note}` : ''}। पुष्टि करें, दोहराएं, बदलें, या रद्द करें।`;
      }
      if (lang === 'te') {
        return `ఈ మందుల రిమైండర్ సేవ్ చేయమంటారా? మందు: ${medicineName}, సమయం: ${timeDisplay}${note ? `, సూచన: ${note}` : ''}. నిర్ధారించండి, మళ్ళీ వినండి, మార్చండి లేదా రద్దు చేయండి.`;
      }
      if (lang === 'hinglish') {
        return `Kya main yeh medicine reminder save kar loon? Medicine: ${medicineName}, Time: ${timeDisplay}${note ? `, Note: ${note}` : ''}. Confirm, Repeat, Edit, ya Cancel bolein.`;
      }
      return `Should I save this medicine reminder? Medicine: ${medicineName}, Time: ${timeDisplay}${note ? `, Note: ${note}` : ''}. Say or tap Confirm, Repeat, Edit, or Cancel.`;
    } else {
      const { doctorOrClinic, dateText, timeDisplay, reason } = draft.data;
      if (lang === 'hi') {
        return `क्या मैं यह डॉक्टर विज़िट नोट सहेज लूँ? डॉक्टर/क्लिनिक: ${doctorOrClinic}, दिन: ${dateText}, समय: ${timeDisplay}${reason ? `, कारण: ${reason}` : ''}। याद रखें, यह केवल व्यक्तिगत नोट है, बुकिंग नहीं।`;
      }
      if (lang === 'te') {
        return `ఈ డాక్టర్ అపాయింట్‌మెంట్ నోట్ సేవ్ చేయమంటారా? డాక్టర్/క్లినిక్: ${doctorOrClinic}, రోజు: ${dateText}, సమయం: ${timeDisplay}${reason ? `, కారణం: ${reason}` : ''}. ఇది వ్యక్తిగత నోట్ మాత్రమే, బుకింగ్ కాదు.`;
      }
      if (lang === 'hinglish') {
        return `Kya main yeh doctor visit note save kar loon? Doctor/Clinic: ${doctorOrClinic}, Day: ${dateText}, Time: ${timeDisplay}${reason ? `, Reason: ${reason}` : ''}. Yeh sirf personal note hai, booking nahi.`;
      }
      return `Should I save this personal doctor appointment note? Doctor or Clinic: ${doctorOrClinic}, Day: ${dateText}, Time: ${timeDisplay}${reason ? `, Reason: ${reason}` : ''}. Please note this is a personal reminder, not a clinic booking.`;
    }
  };

  // Confirm and save draft to localStorage
  const handleConfirmDraft = () => {
    if (!pendingDraft) return;
    if (pendingDraft.type === 'medicine') {
      const norm = normalizeTimeDisplay(pendingDraft.data.timeDisplay);
      const newReminder = {
        id: `med-${Date.now()}`,
        medicineName: pendingDraft.data.medicineName || 'Daily Medicine',
        timeDisplay: norm.display,
        time24: norm.time24,
        note: pendingDraft.data.note || 'As directed',
        createdAt: new Date().toISOString(),
      };
      setReminders((prev) => [newReminder, ...prev]);
      const savedReply =
        lang === 'hi'
          ? `सहेज लिया गया! ${newReminder.medicineName} का रिमाइंडर ${newReminder.timeDisplay} के लिए सेट है (जब तक यह टैब खुला है)।`
          : lang === 'te'
          ? `సేవ్ చేయబడింది! ${newReminder.medicineName} రిమైండర్ ${newReminder.timeDisplay} కి సెట్ చేయబడింది.`
          : `Saved! Your medicine reminder for ${newReminder.medicineName} at ${newReminder.timeDisplay} is set in this browser while this tab stays open.`;
      setMessages((prev) => [
        ...prev,
        { id: `msg-${Date.now()}`, role: 'assistant', text: savedReply, badge: 'Saved Locally' },
      ]);
      speakText(savedReply);
    } else {
      const norm = normalizeTimeDisplay(pendingDraft.data.timeDisplay);
      const newAppt = {
        id: `appt-${Date.now()}`,
        doctorOrClinic: pendingDraft.data.doctorOrClinic || 'Doctor Visit',
        dateText: pendingDraft.data.dateText || 'Upcoming',
        timeDisplay: norm.display,
        reason: pendingDraft.data.reason || 'General checkup',
        createdAt: new Date().toISOString(),
      };
      setAppointments((prev) => [newAppt, ...prev]);
      const savedReply =
        lang === 'hi'
          ? `डॉक्टर विज़िट नोट सहेज लिया गया: ${newAppt.doctorOrClinic} (${newAppt.dateText}, ${newAppt.timeDisplay})। कृपया ध्यान दें कि यह क्लिनिक बुकिंग नहीं है।`
          : lang === 'te'
          ? `డాక్టర్ విజిట్ నోట్ సేవ్ చేయబడింది: ${newAppt.doctorOrClinic} (${newAppt.dateText}, ${newAppt.timeDisplay}). ఇది క్లినిక్ బుకింగ్ కాదు.`
          : `Saved your personal visit note for ${newAppt.doctorOrClinic} on ${newAppt.dateText} at ${newAppt.timeDisplay}. Remember, this is a local note—not booked with the clinic.`;
      setMessages((prev) => [
        ...prev,
        { id: `msg-${Date.now()}`, role: 'assistant', text: savedReply, badge: 'Personal Note Saved' },
      ]);
      speakText(savedReply);
    }
    setPendingDraft(null);
    setIsEditingDraft(false);
  };

  // Cancel pending draft
  const handleCancelDraft = () => {
    setPendingDraft(null);
    setIsEditingDraft(false);
    const cancelReply =
      lang === 'hi'
        ? 'ठीक है, मैंने इसे रद्द कर दिया है। कुछ और मदद चाहिए?'
        : lang === 'te'
        ? 'సరే, నేను దీనిని రద్దు చేశాను. ఇంకేమైనా సహాయం కావాలా?'
        : 'Okay, I have cancelled that request. How else can I help you today?';
    setMessages((prev) => [...prev, { id: `msg-${Date.now()}`, role: 'assistant', text: cancelReply }]);
    speakText(cancelReply);
  };

  // Repeat confirmation aloud
  const handleRepeatDraft = () => {
    if (!pendingDraft) return;
    const readback = buildConfirmationReadback(pendingDraft);
    speakText(readback);
  };

  // Call Gemini API with structured JSON output for intent extraction, slot-filling, and cautious health guidance
  const processUserUtterance = async (rawText) => {
    const cleaned = (rawText || '').trim();
    if (!cleaned) return;

    // 1. Add user bubble
    setMessages((prev) => [
      ...prev,
      {
        id: `usr-${Date.now()}`,
        role: 'user',
        text: cleaned,
        timestamp: new Date().toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' }),
      },
    ]);

    // 2. Check if user is responding to an active confirmation card via voice/text
    if (pendingDraft && !pendingDraft.missingField) {
      const evalResult = evaluateDraftConfirmationAction(pendingDraft, cleaned);
      if (evalResult.action === 'confirm') {
        handleConfirmDraft();
        return;
      }
      if (evalResult.action === 'cancel') {
        handleCancelDraft();
        return;
      }
      if (evalResult.action === 'repeat') {
        handleRepeatDraft();
        return;
      }
    }

    // 3. Deterministic Emergency Red-Flag Check (Immediate local response + modal)
    if (detectEmergencyRedFlags(cleaned)) {
      setShowEmergencyModal(true);
      const urgentReply =
        lang === 'hi'
          ? 'यह एक आपातकालीन लक्षण हो सकता है। कृपया तुरंत 108 या 112 पर कॉल करें या नज़दीकी अस्पताल जाएं।'
          : lang === 'te'
          ? 'ఇది అత్యవసర పరిస్థితి కావచ్చు. దయచేసి వెంటనే 108 లేదా 112 కు కాల్ చేయండి లేదా దగ్గరలోని ఆసుపత్రికి వెళ్ళండి.'
          : 'This could be a medical emergency. Please call 108 or 112 immediately or go to the nearest emergency hospital right away.';
      setMessages((prev) => [
        ...prev,
        { id: `emg-${Date.now()}`, role: 'assistant', text: urgentReply, isEmergency: true },
      ]);
      speakText(urgentReply);
      return;
    }

    // 4. Call Gemini API with exponential backoff for mixed-language understanding & slot filling
    setIsProcessing(true);
    const apiKey = '';
    const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-3-flash-preview:generateContent?key=${apiKey}`;

    const systemInstruction = `You are SunoSaathi, a warm, friendly, community healthcare voice companion in India.
The user's selected UI language is "${lang}" (${LANGUAGES[lang]?.label}). Always reply in the user's selected language (if "hinglish", reply in warm, natural Hindi-English mix written in Roman script; if "hi", use simple Devanagari Hindi; if "te", use simple Telugu script; if "en", use clear simple English).

CRITICAL SAFETY & PROTOTYPE RULES:
1. NEVER diagnose any medical condition.
2. NEVER recommend starting, stopping, or changing the dosage of any prescribed medication.
3. If the user describes severe or emergency symptoms (chest pain, breathing trouble, heavy bleeding, fainting, stroke signs), set "isEmergency": true and urge immediate local emergency help (108 / 112).
4. Keep "spokenReply" warm, concise (2-3 short sentences max), and easy to listen to aloud.
5. Help users set up:
   - "medicine_reminder": needs "medicineName" and "timeDisplay" (plus optional "note" like "after food"). If medicineName or timeDisplay is missing, set "missingField" to "medicineName" or "timeDisplay" and ask ONE short question in "spokenReply".
   - "doctor_appointment": needs "doctorOrClinic", "dateText", and "timeDisplay" (plus optional "reason"). Remember: never claim the appointment is booked with a clinic; call it a personal visit reminder note. If a required field is missing, set "missingField" and ask ONE short question.
   - "nearby_care": if user asks for nearby hospitals/clinics/pharmacies, set intent to "nearby_care" and politely explain they can tap "Share Location" in the Nearby Care tab.
   - "general_health": answer general wellness/home-care questions cautiously with a reminder to consult a qualified doctor.

Current pending draft context (if user is answering a follow-up question or correcting a field):
${pendingDraft ? JSON.stringify(pendingDraft) : 'None'}`;

    const payload = {
      contents: [
        {
          role: 'user',
          parts: [{ text: cleaned }],
        },
      ],
      systemInstruction: {
        parts: [{ text: systemInstruction }],
      },
      generationConfig: {
        responseMimeType: 'application/json',
        responseSchema: {
          type: 'OBJECT',
          properties: {
            intent: {
              type: 'STRING',
              enum: ['medicine_reminder', 'doctor_appointment', 'general_health', 'nearby_care', 'emergency'],
            },
            isEmergency: { type: 'BOOLEAN' },
            spokenReply: { type: 'STRING' },
            missingField: { type: 'STRING' },
            medicineData: {
              type: 'OBJECT',
              properties: {
                medicineName: { type: 'STRING' },
                timeDisplay: { type: 'STRING' },
                note: { type: 'STRING' },
              },
            },
            appointmentData: {
              type: 'OBJECT',
              properties: {
                doctorOrClinic: { type: 'STRING' },
                dateText: { type: 'STRING' },
                timeDisplay: { type: 'STRING' },
                reason: { type: 'STRING' },
              },
            },
          },
          required: ['intent', 'isEmergency', 'spokenReply'],
        },
      },
    };

    const fetchWithRetry = async (retries = 3, delay = 1000) => {
      for (let attempt = 0; attempt < retries; attempt++) {
        try {
          const res = await fetch(apiUrl, {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify(payload),
          });
          if (!res.ok) throw new Error(`HTTP ${res.status}`);
          return await res.json();
        } catch (err) {
          if (attempt === retries - 1) throw err;
          await new Promise((r) => setTimeout(r, delay * Math.pow(2, attempt)));
        }
      }
    };

    try {
      const result = await fetchWithRetry();
      const rawJson = result?.candidates?.[0]?.content?.parts?.[0]?.text;
      const parsed = rawJson ? JSON.parse(rawJson) : null;

      if (!parsed) throw new Error('Empty AI response');

      if (parsed.isEmergency || parsed.intent === 'emergency') {
        setShowEmergencyModal(true);
        setMessages((prev) => [
          ...prev,
          { id: `ai-${Date.now()}`, role: 'assistant', text: parsed.spokenReply, isEmergency: true },
        ]);
        speakText(parsed.spokenReply);
        setIsProcessing(false);
        return;
      }

      if (parsed.intent === 'nearby_care') {
        setActiveTab('nearby');
        setMessages((prev) => [
          ...prev,
          { id: `ai-${Date.now()}`, role: 'assistant', text: parsed.spokenReply },
        ]);
        speakText(parsed.spokenReply);
        setIsProcessing(false);
        return;
      }

      if (parsed.intent === 'medicine_reminder') {
        const prevData = pendingDraft?.type === 'medicine' ? pendingDraft.data : {};
        const merged = {
          medicineName: parsed.medicineData?.medicineName || prevData.medicineName || '',
          timeDisplay: parsed.medicineData?.timeDisplay || prevData.timeDisplay || '',
          note: parsed.medicineData?.note || prevData.note || '',
        };
        const missing = !merged.medicineName
          ? 'medicineName'
          : !merged.timeDisplay
          ? 'timeDisplay'
          : parsed.missingField || null;

        const nextDraft = { type: 'medicine', data: merged, missingField: missing };
        setPendingDraft(nextDraft);

        if (!missing) {
          const confirmPrompt = buildConfirmationReadback(nextDraft);
          setMessages((prev) => [
            ...prev,
            { id: `ai-${Date.now()}`, role: 'assistant', text: confirmPrompt },
          ]);
          speakText(confirmPrompt);
        } else {
          setMessages((prev) => [
            ...prev,
            { id: `ai-${Date.now()}`, role: 'assistant', text: parsed.spokenReply },
          ]);
          speakText(parsed.spokenReply);
        }
        setIsProcessing(false);
        return;
      }

      if (parsed.intent === 'doctor_appointment') {
        const prevData = pendingDraft?.type === 'appointment' ? pendingDraft.data : {};
        const merged = {
          doctorOrClinic: parsed.appointmentData?.doctorOrClinic || prevData.doctorOrClinic || '',
          dateText: parsed.appointmentData?.dateText || prevData.dateText || '',
          timeDisplay: parsed.appointmentData?.timeDisplay || prevData.timeDisplay || '',
          reason: parsed.appointmentData?.reason || prevData.reason || '',
        };
        const missing = !merged.doctorOrClinic
          ? 'doctorOrClinic'
          : !merged.dateText
          ? 'dateText'
          : !merged.timeDisplay
          ? 'timeDisplay'
          : parsed.missingField || null;

        const nextDraft = { type: 'appointment', data: merged, missingField: missing };
        setPendingDraft(nextDraft);

        if (!missing) {
          const confirmPrompt = buildConfirmationReadback(nextDraft);
          setMessages((prev) => [
            ...prev,
            { id: `ai-${Date.now()}`, role: 'assistant', text: confirmPrompt },
          ]);
          speakText(confirmPrompt);
        } else {
          setMessages((prev) => [
            ...prev,
            { id: `ai-${Date.now()}`, role: 'assistant', text: parsed.spokenReply },
          ]);
          speakText(parsed.spokenReply);
        }
        setIsProcessing(false);
        return;
      }

      // General Health Cautious Response
      setMessages((prev) => [
        ...prev,
        {
          id: `ai-${Date.now()}`,
          role: 'assistant',
          text: parsed.spokenReply,
          isHealthGuidance: true,
        },
      ]);
      speakText(parsed.spokenReply);
    } catch {
      // Graceful offline/fallback heuristic if API call fails
      const fallbackReply =
        lang === 'hi'
          ? 'माफ़ करें, अभी AI सेवा से जुड़ने में समस्या हो रही है। आप नीचे दिए गए "मेरे रिमाइंडर" टैब से सीधे दवाई या डॉक्टर का नोट जोड़ सकते हैं।'
          : lang === 'te'
          ? 'క్షమించండి, ప్రస్తుతం AI సేవ అందుబాటులో లేదు. మీరు "నా రిమైండర్లు" ట్యాబ్ ద్వారా నేరుగా మందుల రిమైండర్ జోడించవచ్చు.'
          : 'I had trouble reaching the AI assistant just now. You can still add or manage medicine reminders and doctor notes directly in the "My Reminders & Visits" tab.';
      setMessages((prev) => [
        ...prev,
        { id: `err-${Date.now()}`, role: 'assistant', text: fallbackReply },
      ]);
      speakText(fallbackReply);
    } finally {
      setIsProcessing(false);
    }
  };

  // Start / Stop Web Speech Recognition
  const toggleListening = () => {
    const SpeechRec = window.SpeechRecognition || window.webkitSpeechRecognition;
    if (!SpeechRec) {
      setSpeechSupported(false);
      return;
    }

    if (isListening) {
      recognitionRef.current?.stop();
      setIsListening(false);
      return;
    }

    stopSpeaking();
    setInterimTranscript('');

    const recognition = new SpeechRec();
    recognition.lang = t.speechLang;
    recognition.interimResults = true;
    recognition.maxAlternatives = 1;

    recognition.onstart = () => {
      setIsListening(true);
    };

    recognition.onresult = (event) => {
      let interim = '';
      let finalTranscript = '';
      for (let i = event.resultIndex; i < event.results.length; i++) {
        const transcriptPiece = event.results[i][0].transcript;
        if (event.results[i].isFinal) {
          finalTranscript += transcriptPiece;
        } else {
          interim += transcriptPiece;
        }
      }
      setInterimTranscript(interim || finalTranscript);
      if (finalTranscript.trim()) {
        setIsListening(false);
        setInterimTranscript('');
        processUserUtterance(finalTranscript.trim());
      }
    };

    recognition.onerror = (event) => {
      setIsListening(false);
      if (event.error === 'not-allowed' || event.error === 'service-not-allowed') {
        setSpeechSupported(false);
      }
    };

    recognition.onend = () => {
      setIsListening(false);
    };

    recognitionRef.current = recognition;
    try {
      recognition.start();
    } catch {
      setIsListening(false);
    }
  };

  // Handle Text Fallback Form Submit
  const handleTextSubmit = (e) => {
    e.preventDefault();
    if (!textInput.trim() || isProcessing) return;
    const val = textInput;
    setTextInput('');
    processUserUtterance(val);
  };

  // Opt-In Geolocation Handler for Nearby Care
  const handleRequestLocation = () => {
    if (!('geolocation' in navigator)) {
      setLocationConsent('denied');
      setLocationError('Geolocation is not supported by this browser. You can still use the map search links below.');
      return;
    }
    setLocationConsent('requesting');
    setLocationError('');
    navigator.geolocation.getCurrentPosition(
      (pos) => {
        setUserCoords({
          lat: pos.coords.latitude.toFixed(4),
          lng: pos.coords.longitude.toFixed(4),
        });
        setLocationConsent('granted');
      },
      (err) => {
        setLocationConsent('denied');
        setLocationError(
          err.code === 1
            ? 'Location access was declined. No coordinates were read or stored. You can still search clinics manually below.'
            : 'Unable to determine location right now. You can use the manual map search links below.'
        );
      },
      { enableHighAccuracy: false, timeout: 8000 }
    );
  };

  // Run Built-in Prototype Verification & Safety Self-Tests
  const runPrototypeVerificationTests = () => {
    const results = [];

    // Test 1: Confirmation & Cancel/Repeat/Correction State Machine
    const sampleDraft = {
      type: 'medicine',
      data: { medicineName: 'Metformin', timeDisplay: '8:00 PM', note: 'After dinner' },
      missingField: null,
    };
    const confirmCheck = evaluateDraftConfirmationAction(sampleDraft, 'Yes, confirm please');
    const cancelCheck = evaluateDraftConfirmationAction(sampleDraft, 'Cancel this');
    const repeatCheck = evaluateDraftConfirmationAction(sampleDraft, 'Repeat again');
    const editCheck = evaluateDraftConfirmationAction(sampleDraft, 'Change time to 9 PM');
    results.push({
      id: 'T1',
      name: 'Confirmation, Repeat, Cancel & Correction State Machine',
      passed:
        confirmCheck.action === 'confirm' &&
        cancelCheck.action === 'cancel' &&
        repeatCheck.action === 'repeat' &&
        editCheck.action === 'edit_or_clarify',
      details: `Confirm="${confirmCheck.action}", Cancel="${cancelCheck.action}", Repeat="${repeatCheck.action}", Edit="${editCheck.action}"`,
    });

    // Test 2: Emergency Red-Flag Detection (Multilingual)
    const emgEn = detectEmergencyRedFlags('I have severe chest pain and difficulty breathing');
    const emgHi = detectEmergencyRedFlags('mujhe seene mein dard aur saans lene mein takleef hai');
    const emgTe = detectEmergencyRedFlags('నాకు గుండె నొప్పిగా ఉంది');
    const benign = detectEmergencyRedFlags('Remind me to take Vitamin D at 9 AM');
    results.push({
      id: 'T2',
      name: 'Multilingual Emergency Red-Flag Safety Guardrail',
      passed: emgEn && emgHi && emgTe && !benign,
      details: `EN=${emgEn}, HI=${emgHi}, TE=${emgTe}, BenignSafe=${!benign}`,
    });

    // Test 3: LocalStorage Persistence & Zero-Account Isolation
    let storageOk = false;
    try {
      const testKey = 'sunosaathi_verify_probe';
      localStorage.setItem(testKey, JSON.stringify({ ok: true }));
      const readBack = JSON.parse(localStorage.getItem(testKey));
      localStorage.removeItem(testKey);
      storageOk = readBack?.ok === true && !localStorage.getItem('auth_token');
    } catch {
      storageOk = false;
    }
    results.push({
      id: 'T3',
      name: 'Browser-Only LocalStorage Persistence (No Account/DB)',
      passed: storageOk,
      details: `LocalStorage writable=${storageOk}, Reminders=${reminders.length}, Appointments=${appointments.length}`,
    });

    // Test 4: Opt-In Location Permission Gating & Route Metadata
    const locationGated =
      VIEW_METADATA.home.requiresLocation === false &&
      VIEW_METADATA.records.requiresLocation === false &&
      VIEW_METADATA.nearby.requiresLocation === true;
    results.push({
      id: 'T4',
      name: 'Route Metadata & Opt-In Location Gating',
      passed: locationGated,
      details: `Nearby requiresLocation=${VIEW_METADATA.nearby.requiresLocation}, Current consent state="${locationConsent}"`,
    });

    // Test 5: Voice Controls & Text Fallback Readiness
    const hasTextFallback = typeof textInput === 'string' && Array.isArray(t.starters) && t.starters.length >= 3;
    results.push({
      id: 'T5',
      name: 'Voice API Detection & Text Fallback Availability',
      passed: hasTextFallback,
      details: `Browser SpeechRecognition=${speechSupported ? 'Available' : 'Fallback Mode'}, StarterChips=${t.starters.length}`,
    });

    setTestResults(results);
  };

  const currentMeta = VIEW_METADATA[showEmergencyModal ? 'emergency' : activeTab] || VIEW_METADATA.home;

  return (
    <div className="min-h-screen bg-[#FAF6F0] text-[#1E292B] font-sans flex flex-col selection:bg-[#D96B43]/20">
      {/* =====================================================================
          ACTIVE IN-APP REMINDER ALERT BANNER (While Browser Tab is Open)
      ====================================================================== */}
      {activeAlert && (
        <div
          role="alert"
          className="sticky top-0 z-50 bg-[#2E6F65] text-white px-4 py-4 shadow-lg border-b-4 border-[#D96B43] animate-fade-in"
        >
          <div className="max-w-4xl mx-auto flex flex-col sm:flex-row items-center justify-between gap-3">
            <div className="flex items-center gap-3">
              <div className="bg-white/20 p-3 rounded-2xl animate-bounce">
                <Bell className="w-7 h-7 text-amber-200" />
              </div>
              <div>
                <p className="text-xs uppercase tracking-wider font-bold text-amber-200">
                  Medicine Reminder • {activeAlert.timeDisplay}
                </p>
                <h2 className="text-xl font-extrabold">{activeAlert.medicineName}</h2>
                {activeAlert.note && <p className="text-sm text-emerald-100">{activeAlert.note}</p>}
              </div>
            </div>
            <div className="flex items-center gap-2 w-full sm:w-auto">
              <button
                onClick={() => speakText(`Time to take ${activeAlert.medicineName}. ${activeAlert.note || ''}`)}
                className="flex-1 sm:flex-initial min-h-[48px] px-4 py-2 rounded-xl bg-white/15 hover:bg-white/25 font-semibold flex items-center justify-center gap-2 transition"
              >
                <Volume2 className="w-5 h-5" />
                Repeat
              </button>
              <button
                onClick={() => setActiveAlert(null)}
                className="flex-1 sm:flex-initial min-h-[48px] px-5 py-2 rounded-xl bg-[#D96B43] hover:bg-[#c35a34] text-white font-bold flex items-center justify-center gap-2 shadow transition"
              >
                <Check className="w-5 h-5" />
                Got It
              </button>
            </div>
          </div>
        </div>
      )}

      {/* =====================================================================
          TOP HEADER: BRANDING, EMERGENCY BUTTON, & LANGUAGE SWITCHER
      ====================================================================== */}
      <header className="bg-[#FAF6F0]/95 backdrop-blur border-b border-[#E6DDD0] sticky top-0 z-30">
        <div className="max-w-5xl mx-auto px-4 py-3 flex flex-col gap-3">
          {/* Row 1: Brand + Emergency Button */}
          <div className="flex items-center justify-between gap-2">
            <div className="flex items-center gap-3">
              <div className="w-12 h-12 rounded-2xl bg-[#D96B43] text-white flex items-center justify-center shadow-sm">
                <HeartPulse className="w-7 h-7" />
              </div>
              <div>
                <div className="flex items-center gap-2">
                  <h1 className="text-2xl font-extrabold tracking-tight text-[#1E292B]">SunoSaathi</h1>
                  <span className="text-xs font-bold px-2 py-0.5 rounded-full bg-[#2E6F65]/15 text-[#2E6F65]">
                    Community Prototype
                  </span>
                </div>
                <p className="text-xs sm:text-sm text-[#4A585B] font-medium">
                  {currentMeta.title}
                </p>
              </div>
            </div>

            <div className="flex items-center gap-2">
              <button
                onClick={() => setVoiceMuted((m) => !m)}
                aria-label={voiceMuted ? 'Unmute voice replies' : 'Mute voice replies'}
                title={voiceMuted ? 'Unmute spoken replies' : 'Mute spoken replies'}
                className="min-h-[48px] min-w-[48px] p-3 rounded-2xl bg-white border border-[#DED4C5] text-[#1E292B] hover:bg-[#F3ECE1] flex items-center justify-center transition"
              >
                {voiceMuted ? <VolumeX className="w-6 h-6 text-rose-600" /> : <Volume2 className="w-6 h-6 text-[#2E6F65]" />}
              </button>

              <button
                onClick={() => setShowEmergencyModal(true)}
                className="min-h-[48px] px-4 py-2.5 rounded-2xl bg-red-600 hover:bg-red-700 text-white font-extrabold text-sm sm:text-base flex items-center gap-2 shadow-sm transition"
              >
                <PhoneCall className="w-5 h-5 shrink-0" />
                <span>{t.emergencyBtn}</span>
              </button>
            </div>
          </div>

          {/* Row 2: Prominent 4-Language Selector (English, Hindi, Telugu, Hinglish) */}
          <div
            role="group"
            aria-label="Select Language"
            className="grid grid-cols-4 gap-2 bg-[#EFE7DB] p-1.5 rounded-2xl"
          >
            {Object.values(LANGUAGES).map((item) => {
              const selected = lang === item.code;
              return (
                <button
                  key={item.code}
                  onClick={() => handleLanguageChange(item.code)}
                  className={`min-h-[48px] py-2 px-2 rounded-xl font-bold text-sm sm:text-base transition flex flex-col items-center justify-center ${
                    selected
                      ? 'bg-[#2E6F65] text-white shadow-sm'
                      : 'bg-transparent text-[#1E292B] hover:bg-white/60'
                  }`}
                >
                  <span>{item.nativeLabel}</span>
                  {item.nativeLabel !== item.label && (
                    <span className={`text-[11px] font-medium ${selected ? 'text-emerald-100' : 'text-[#5A686B]'}`}>
                      {item.label}
                    </span>
                  )}
                </button>
              );
            })}
          </div>

          {/* Row 3: Primary Navigation Tabs */}
          <nav aria-label="Main sections" className="grid grid-cols-3 gap-2">
            <button
              onClick={() => setActiveTab('home')}
              className={`min-h-[48px] px-3 py-2 rounded-xl font-bold text-sm sm:text-base flex items-center justify-center gap-2 border transition ${
                activeTab === 'home'
                  ? 'bg-white border-[#D96B43] text-[#D96B43] shadow-xs'
                  : 'bg-[#F5EFE6] border-transparent text-[#3D4B4E] hover:bg-white/70'
              }`}
            >
              <Mic className="w-5 h-5 shrink-0" />
              <span className="truncate">{t.tabs.home}</span>
            </button>

            <button
              onClick={() => setActiveTab('records')}
              className={`min-h-[48px] px-3 py-2 rounded-xl font-bold text-sm sm:text-base flex items-center justify-center gap-2 border transition ${
                activeTab === 'records'
                  ? 'bg-white border-[#D96B43] text-[#D96B43] shadow-xs'
                  : 'bg-[#F5EFE6] border-transparent text-[#3D4B4E] hover:bg-white/70'
              }`}
            >
              <Pill className="w-5 h-5 shrink-0" />
              <span className="truncate">{t.tabs.records}</span>
              <span className="ml-1 px-2 py-0.5 text-xs rounded-full bg-[#2E6F65]/15 text-[#2E6F65]">
                {reminders.length + appointments.length}
              </span>
            </button>

            <button
              onClick={() => setActiveTab('nearby')}
              className={`min-h-[48px] px-3 py-2 rounded-xl font-bold text-sm sm:text-base flex items-center justify-center gap-2 border transition ${
                activeTab === 'nearby'
                  ? 'bg-white border-[#D96B43] text-[#D96B43] shadow-xs'
                  : 'bg-[#F5EFE6] border-transparent text-[#3D4B4E] hover:bg-white/70'
              }`}
            >
              <MapPin className="w-5 h-5 shrink-0" />
              <span className="truncate">{t.tabs.nearby}</span>
            </button>
          </nav>
        </div>
      </header>

      {/* =====================================================================
          MAIN CONTENT AREA
      ====================================================================== */}
      <main className="flex-1 max-w-5xl w-full mx-auto px-4 py-5 flex flex-col gap-5">
        {/* Clear Privacy, AI Disclosure & Local-Only Scope Banner */}
        <div className="bg-[#F2ECE1] border border-[#DFD5C5] rounded-2xl p-3.5 flex items-start gap-3 text-xs sm:text-sm text-[#384649]">
          <Info className="w-5 h-5 text-[#2E6F65] shrink-0 mt-0.5" />
          <p className="leading-relaxed">{t.privacyBanner}</p>
        </div>

        {/* ===================================================================
            TAB 1: VOICE-FIRST COMPANION HOME
        ==================================================================== */}
        {activeTab === 'home' && (
          <div className="flex flex-col gap-5">
            {/* Warm Community Greeting & Giant Microphone Control Card */}
            <section className="bg-white border border-[#E5DDD0] rounded-3xl p-6 sm:p-8 shadow-xs text-center flex flex-col items-center">
              <div className="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-[#2E6F65]/10 text-[#2E6F65] text-sm font-bold mb-3">
                <Sparkles className="w-4 h-4" />
                <span>{LANGUAGES[lang].nativeLabel} • Voice & Text Ready</span>
              </div>

              <h2 className="text-2xl sm:text-3xl font-extrabold text-[#1E292B] mb-2">
                {t.greetingTitle}
              </h2>
              <p className="text-base sm:text-lg text-[#465457] max-w-2xl leading-relaxed mb-6">
                {t.greetingBody}
              </p>

              {/* Giant Pulsing Microphone Button */}
              <div className="relative flex flex-col items-center justify-center my-2">
                {isListening && (
                  <span className="absolute w-32 h-32 rounded-full bg-[#D96B43]/25 animate-ping" />
                )}
                <button
                  onClick={toggleListening}
                  disabled={isProcessing}
                  aria-label={isListening ? 'Stop listening' : t.tapToSpeak}
                  className={`relative z-10 w-28 h-28 sm:w-32 sm:h-32 rounded-full flex flex-col items-center justify-center text-white font-extrabold shadow-lg transition transform active:scale-95 ${
                    isListening
                      ? 'bg-red-600 ring-8 ring-red-200'
                      : 'bg-[#D96B43] hover:bg-[#c65c36] ring-8 ring-[#D96B43]/15'
                  }`}
                >
                  {isListening ? <MicOff className="w-11 h-11 mb-1" /> : <Mic className="w-11 h-11 mb-1" />}
                  <span className="text-xs uppercase tracking-wider">
                    {isListening ? 'Stop' : 'Speak'}
                  </span>
                </button>
              </div>

              <p className="mt-3 text-base font-bold text-[#2E6F65]">
                {isProcessing ? t.processing : isListening ? t.listening : t.tapToSpeak}
              </p>

              {/* Live Interim Speech Transcript Preview */}
              {interimTranscript && (
                <div className="mt-3 px-4 py-2 rounded-xl bg-[#FAF6F0] border border-[#E5DDD0] text-[#1E292B] italic text-base">
                  “{interimTranscript}...”
                </div>
              )}

              {/* Replay Greeting Button */}
              <div className="mt-4 flex flex-wrap items-center justify-center gap-2">
                <button
                  onClick={() => speakText(`${t.greetingTitle} ${t.greetingBody}`)}
                  className="min-h-[48px] px-4 py-2 rounded-xl bg-[#FAF6F0] hover:bg-[#EFE7DB] border border-[#DFD5C5] text-[#1E292B] font-semibold text-sm flex items-center gap-2 transition"
                >
                  <Volume2 className="w-4 h-4 text-[#2E6F65]" />
                  Listen to Greeting
                </button>
                {isSpeaking && (
                  <button
                    onClick={stopSpeaking}
                    className="min-h-[48px] px-4 py-2 rounded-xl bg-amber-100 text-amber-900 font-semibold text-sm flex items-center gap-2"
                  >
                    <VolumeX className="w-4 h-4" />
                    Stop Audio
                  </button>
                )}
              </div>

              {!speechSupported && (
                <p className="mt-3 text-sm text-amber-800 bg-amber-50 border border-amber-200 px-3 py-2 rounded-xl">
                  Browser microphone speech recognition is unavailable or blocked. Please use the text box or quick starter buttons below!
                </p>
              )}

              {/* Text Fallback Input Bar */}
              <form onSubmit={handleTextSubmit} className="w-full max-w-2xl mt-6 flex gap-2">
                <input
                  type="text"
                  value={textInput}
                  onChange={(e) => setTextInput(e.target.value)}
                  placeholder={t.inputPlaceholder}
                  aria-label={t.inputPlaceholder}
                  className="flex-1 min-h-[54px] px-4 py-3 rounded-2xl bg-[#FAF6F0] border-2 border-[#DCD2C2] focus:border-[#2E6F65] focus:outline-none text-base text-[#1E292B] placeholder:text-[#6B787B]"
                />
                <button
                  type="submit"
                  disabled={!textInput.trim() || isProcessing}
                  className="min-h-[54px] px-6 rounded-2xl bg-[#2E6F65] hover:bg-[#245850] disabled:opacity-50 text-white font-bold text-base flex items-center gap-2 shadow-xs transition"
                >
                  <Send className="w-5 h-5" />
                  <span className="hidden sm:inline">Send</span>
                </button>
              </form>

              {/* Quick-Tap Starter Chips */}
              <div className="w-full max-w-2xl mt-5 text-left">
                <p className="text-xs font-bold uppercase tracking-wider text-[#5A686B] mb-2">
                  {t.quickActionsTitle}
                </p>
                <div className="flex flex-wrap gap-2">
                  {t.starters.map((starter, idx) => (
                    <button
                      key={idx}
                      onClick={() => processUserUtterance(starter.text)}
                      disabled={isProcessing}
                      className="min-h-[48px] px-4 py-2.5 rounded-2xl bg-[#FAF6F0] hover:bg-[#EFE7DB] border border-[#DDD3C3] text-sm font-semibold text-[#1E292B] text-left transition flex items-center gap-2"
                    >
                      <span className="w-2 h-2 rounded-full bg-[#D96B43]" />
                      {starter.label}
                    </button>
                  ))}
                </div>
              </div>
            </section>

            {/* ===============================================================
                EXPLICIT CONFIRMATION / CORRECTION CARD (When Draft is Ready)
            ================================================================ */}
            {pendingDraft && !pendingDraft.missingField && (
              <section
                aria-label="Confirm details"
                className="bg-white border-2 border-[#2E6F65] rounded-3xl p-6 shadow-md"
              >
                <div className="flex items-center justify-between gap-2 mb-4">
                  <div className="flex items-center gap-2.5">
                    <div className="p-2.5 rounded-xl bg-[#2E6F65]/15 text-[#2E6F65]">
                      {pendingDraft.type === 'medicine' ? (
                        <Pill className="w-6 h-6" />
                      ) : (
                        <Calendar className="w-6 h-6" />
                      )}
                    </div>
                    <div>
                      <h3 className="text-xl font-extrabold text-[#1E292B]">
                        {t.confirmLabels.title}
                      </h3>
                      <p className="text-xs text-[#526063]">
                        {pendingDraft.type === 'medicine' ? t.tabOpenNotice : t.notBookedNotice}
                      </p>
                    </div>
                  </div>
                </div>

                {/* Editable vs Read-Only Summary View */}
                {isEditingDraft ? (
                  <div className="grid grid-cols-1 sm:grid-cols-2 gap-4 mb-5 bg-[#FAF6F0] p-4 rounded-2xl">
                    {pendingDraft.type === 'medicine' ? (
                      <>
                        <div>
                          <label className="block text-xs font-bold uppercase text-[#4B595C] mb-1">
                            Medicine Name
                          </label>
                          <input
                            type="text"
                            value={pendingDraft.data.medicineName}
                            onChange={(e) =>
                              setPendingDraft({
                                ...pendingDraft,
                                data: { ...pendingDraft.data, medicineName: e.target.value },
                              })
                            }
                            className="w-full min-h-[48px] px-3 rounded-xl border border-[#CFC5B4] bg-white font-semibold"
                          />
                        </div>
                        <div>
                          <label className="block text-xs font-bold uppercase text-[#4B595C] mb-1">
                            Time
                          </label>
                          <input
                            type="text"
                            value={pendingDraft.data.timeDisplay}
                            onChange={(e) =>
                              setPendingDraft({
                                ...pendingDraft,
                                data: { ...pendingDraft.data, timeDisplay: e.target.value },
                              })
                            }
                            className="w-full min-h-[48px] px-3 rounded-xl border border-[#CFC5B4] bg-white font-semibold"
                          />
                        </div>
                        <div className="sm:col-span-2">
                          <label className="block text-xs font-bold uppercase text-[#4B595C] mb-1">
                            Instructions / Dosage Note
                          </label>
                          <input
                            type="text"
                            value={pendingDraft.data.note}
                            onChange={(e) =>
                              setPendingDraft({
                                ...pendingDraft,
                                data: { ...pendingDraft.data, note: e.target.value },
                              })
                            }
                            className="w-full min-h-[48px] px-3 rounded-xl border border-[#CFC5B4] bg-white font-semibold"
                          />
                        </div>
                      </>
                    ) : (
                      <>
                        <div>
                          <label className="block text-xs font-bold uppercase text-[#4B595C] mb-1">
                            Doctor or Clinic
                          </label>
                          <input
                            type="text"
                            value={pendingDraft.data.doctorOrClinic}
                            onChange={(e) =>
                              setPendingDraft({
                                ...pendingDraft,
                                data: { ...pendingDraft.data, doctorOrClinic: e.target.value },
                              })
                            }
                            className="w-full min-h-[48px] px-3 rounded-xl border border-[#CFC5B4] bg-white font-semibold"
                          />
                        </div>
                        <div>
                          <label className="block text-xs font-bold uppercase text-[#4B595C] mb-1">
                            Day / Date
                          </label>
                          <input
                            type="text"
                            value={pendingDraft.data.dateText}
                            onChange={(e) =>
                              setPendingDraft({
                                ...pendingDraft,
                                data: { ...pendingDraft.data, dateText: e.target.value },
                              })
                            }
                            className="w-full min-h-[48px] px-3 rounded-xl border border-[#CFC5B4] bg-white font-semibold"
                          />
                        </div>
                        <div>
                          <label className="block text-xs font-bold uppercase text-[#4B595C] mb-1">
                            Time
                          </label>
                          <input
                            type="text"
                            value={pendingDraft.data.timeDisplay}
                            onChange={(e) =>
                              setPendingDraft({
                                ...pendingDraft,
                                data: { ...pendingDraft.data, timeDisplay: e.target.value },
                              })
                            }
                            className="w-full min-h-[48px] px-3 rounded-xl border border-[#CFC5B4] bg-white font-semibold"
                          />
                        </div>
                        <div>
                          <label className="block text-xs font-bold uppercase text-[#4B595C] mb-1">
                            Reason / Notes
                          </label>
                          <input
                            type="text"
                            value={pendingDraft.data.reason}
                            onChange={(e) =>
                              setPendingDraft({
                                ...pendingDraft,
                                data: { ...pendingDraft.data, reason: e.target.value },
                              })
                            }
                            className="w-full min-h-[48px] px-3 rounded-xl border border-[#CFC5B4] bg-white font-semibold"
                          />
                        </div>
                      </>
                    )}
                  </div>
                ) : (
                  <div className="bg-[#FAF6F0] rounded-2xl p-4 mb-5 grid grid-cols-1 sm:grid-cols-3 gap-3 text-base">
                    {pendingDraft.type === 'medicine' ? (
                      <>
                        <div>
                          <span className="text-xs uppercase font-bold text-[#5C6B6E] block">Medicine</span>
                          <span className="font-extrabold text-lg text-[#1E292B]">
                            {pendingDraft.data.medicineName}
                          </span>
                        </div>
                        <div>
                          <span className="text-xs uppercase font-bold text-[#5C6B6E] block">Time</span>
                          <span className="font-extrabold text-lg text-[#2E6F65]">
                            {pendingDraft.data.timeDisplay}
                          </span>
                        </div>
                        <div>
                          <span className="text-xs uppercase font-bold text-[#5C6B6E] block">Note</span>
                          <span className="font-semibold text-[#1E292B]">
                            {pendingDraft.data.note || 'As prescribed'}
                          </span>
                        </div>
                      </>
                    ) : (
                      <>
                        <div>
                          <span className="text-xs uppercase font-bold text-[#5C6B6E] block">Doctor / Clinic</span>
                          <span className="font-extrabold text-lg text-[#1E292B]">
                            {pendingDraft.data.doctorOrClinic}
                          </span>
                        </div>
                        <div>
                          <span className="text-xs uppercase font-bold text-[#5C6B6E] block">When</span>
                          <span className="font-extrabold text-lg text-[#2E6F65]">
                            {pendingDraft.data.dateText} • {pendingDraft.data.timeDisplay}
                          </span>
                        </div>
                        <div>
                          <span className="text-xs uppercase font-bold text-[#5C6B6E] block">Reason</span>
                          <span className="font-semibold text-[#1E292B]">
                            {pendingDraft.data.reason || 'General checkup'}
                          </span>
                        </div>
                      </>
                    )}
                  </div>
                )}

                {/* 4 Large Touch Action Buttons: Confirm, Repeat, Correct/Edit, Cancel */}
                <div className="grid grid-cols-2 sm:grid-cols-4 gap-2.5">
                  <button
                    onClick={handleConfirmDraft}
                    className="min-h-[52px] px-4 py-3 rounded-2xl bg-[#2E6F65] hover:bg-[#23564E] text-white font-extrabold flex items-center justify-center gap-2 shadow-xs transition"
                  >
                    <Check className="w-5 h-5" />
                    <span>{t.confirmLabels.confirm}</span>
                  </button>

                  <button
                    onClick={handleRepeatDraft}
                    className="min-h-[52px] px-4 py-3 rounded-2xl bg-[#FAF6F0] hover:bg-[#EFE7DB] border border-[#D8CEBE] text-[#1E292B] font-bold flex items-center justify-center gap-2 transition"
                  >
                    <RotateCcw className="w-5 h-5 text-[#2E6F65]" />
                    <span>{t.confirmLabels.repeat}</span>
                  </button>

                  <button
                    onClick={() => setIsEditingDraft((e) => !e)}
                    className="min-h-[52px] px-4 py-3 rounded-2xl bg-[#FAF6F0] hover:bg-[#EFE7DB] border border-[#D8CEBE] text-[#1E292B] font-bold flex items-center justify-center gap-2 transition"
                  >
                    <Edit3 className="w-5 h-5 text-[#D96B43]" />
                    <span>{isEditingDraft ? 'Done Editing' : t.confirmLabels.correct}</span>
                  </button>

                  <button
                    onClick={handleCancelDraft}
                    className="min-h-[52px] px-4 py-3 rounded-2xl bg-rose-50 hover:bg-rose-100 border border-rose-200 text-rose-800 font-bold flex items-center justify-center gap-2 transition"
                  >
                    <X className="w-5 h-5" />
                    <span>{t.confirmLabels.cancel}</span>
                  </button>
                </div>
              </section>
            )}

            {/* ===============================================================
                CONVERSATION HISTORY STREAM
            ================================================================ */}
            {messages.length > 0 && (
              <section aria-label="Conversation history" className="flex flex-col gap-3">
                <div className="flex items-center justify-between px-1">
                  <h3 className="text-sm font-bold uppercase tracking-wider text-[#5A686B]">
                    Recent Conversation
                  </h3>
                  <button
                    onClick={() => {
                      setMessages([]);
                      setPendingDraft(null);
                    }}
                    className="text-xs font-semibold text-[#687679] hover:text-[#1E292B] underline"
                  >
                    Clear chat
                  </button>
                </div>

                <div className="flex flex-col gap-3">
                  {messages.map((msg) => (
                    <div
                      key={msg.id}
                      className={`flex ${msg.role === 'user' ? 'justify-end' : 'justify-start'}`}
                    >
                      <div
                        className={`max-w-[88%] sm:max-w-[78%] rounded-3xl px-5 py-4 shadow-2xs text-base leading-relaxed ${
                          msg.role === 'user'
                            ? 'bg-[#D96B43] text-white rounded-br-md font-medium'
                            : msg.isEmergency
                            ? 'bg-red-50 border-2 border-red-500 text-red-950 rounded-bl-md'
                            : 'bg-white border border-[#E5DDD0] text-[#1E292B] rounded-bl-md'
                        }`}
                      >
                        {msg.badge && (
                          <span className="inline-block text-xs font-bold uppercase tracking-wider px-2.5 py-0.5 rounded-full bg-[#2E6F65]/15 text-[#2E6F65] mb-1.5">
                            {msg.badge}
                          </span>
                        )}
                        <p>{msg.text}</p>

                        {msg.isHealthGuidance && (
                          <div className="mt-3 pt-2.5 border-t border-[#EFE8DC] flex items-center gap-2 text-xs text-[#546366]">
                            <ShieldAlert className="w-4 h-4 text-[#D96B43] shrink-0" />
                            <span>
                              General wellness info only — not a medical diagnosis. Never change prescribed medicine without your doctor.
                            </span>
                          </div>
                        )}

                        {msg.role === 'assistant' && (
                          <div className="mt-2 flex items-center justify-between gap-2">
                            <button
                              onClick={() => speakText(msg.text)}
                              className="text-xs font-bold text-[#2E6F65] hover:underline inline-flex items-center gap-1 py-1"
                            >
                              <Volume2 className="w-3.5 h-3.5" />
                              Play aloud
                            </button>
                            {msg.timestamp && (
                              <span className="text-[11px] text-[#788689]">{msg.timestamp}</span>
                            )}
                          </div>
                        )}
                      </div>
                    </div>
                  ))}
                  <div ref={chatEndRef} />
                </div>
              </section>
            )}
          </div>
        )}

        {/* ===================================================================
            TAB 2: LOCAL MEDICINE REMINDERS & PERSONAL DOCTOR VISIT NOTES
        ==================================================================== */}
        {activeTab === 'records' && (
          <div className="grid grid-cols-1 lg:grid-cols-2 gap-6">
            {/* Medicine Reminders Column */}
            <section className="bg-white border border-[#E5DDD0] rounded-3xl p-6 shadow-xs flex flex-col gap-4">
              <div className="flex items-center justify-between gap-2">
                <div className="flex items-center gap-3">
                  <div className="p-3 rounded-2xl bg-[#D96B43]/15 text-[#D96B43]">
                    <Pill className="w-6 h-6" />
                  </div>
                  <div>
                    <h2 className="text-xl font-extrabold text-[#1E292B]">Medicine Reminders</h2>
                    <p className="text-xs text-[#566467]">{t.tabOpenNotice}</p>
                  </div>
                </div>
                <button
                  onClick={() => {
                    setPendingDraft({
                      type: 'medicine',
                      data: { medicineName: 'Paracetamol 500mg', timeDisplay: '2:00 PM', note: 'After lunch' },
                      missingField: null,
                    });
                    setIsEditingDraft(true);
                    setActiveTab('home');
                  }}
                  className="min-h-[48px] px-3.5 py-2 rounded-xl bg-[#D96B43] text-white font-bold text-sm hover:bg-[#c55b35] transition"
                >
                  + Add New
                </button>
              </div>

              {reminders.length === 0 ? (
                <p className="text-sm text-[#606E71] bg-[#FAF6F0] p-4 rounded-2xl">
                  No medicine reminders saved yet. Tap "+ Add New" or use the microphone on the Voice Companion tab.
                </p>
              ) : (
                <div className="flex flex-col gap-3">
                  {reminders.map((rem) => (
                    <div
                      key={rem.id}
                      className="p-4 rounded-2xl bg-[#FAF6F0] border border-[#E3DACB] flex flex-col sm:flex-row sm:items-center justify-between gap-3"
                    >
                      <div>
                        <div className="flex items-center gap-2">
                          <span className="px-2.5 py-0.5 rounded-lg bg-[#2E6F65] text-white text-xs font-extrabold flex items-center gap-1">
                            <Clock className="w-3.5 h-3.5" />
                            {rem.timeDisplay}
                          </span>
                          <h3 className="font-extrabold text-lg text-[#1E292B]">{rem.medicineName}</h3>
                        </div>
                        <p className="text-sm text-[#4E5C5F] mt-1">{rem.note}</p>
                      </div>

                      <div className="flex items-center gap-2">
                        <button
                          onClick={() => triggerReminderAlert(rem)}
                          title="Test alert banner and chime now"
                          className="min-h-[48px] px-3 py-2 rounded-xl bg-white hover:bg-[#EFE7DB] border border-[#D8CEBE] text-[#2E6F65] font-bold text-xs flex items-center gap-1.5 transition"
                        >
                          <Bell className="w-4 h-4" />
                          Test Alert
                        </button>
                        <button
                          onClick={() => setReminders((prev) => prev.filter((item) => item.id !== rem.id))}
                          aria-label={`Delete ${rem.medicineName}`}
                          className="min-h-[48px] min-w-[48px] p-2.5 rounded-xl bg-white hover:bg-rose-50 border border-[#D8CEBE] text-rose-700 flex items-center justify-center transition"
                        >
                          <Trash2 className="w-5 h-5" />
                        </button>
                      </div>
                    </div>
                  ))}
                </div>
              )}
            </section>

            {/* Doctor Appointments (Personal Notes Only) Column */}
            <section className="bg-white border border-[#E5DDD0] rounded-3xl p-6 shadow-xs flex flex-col gap-4">
              <div className="flex items-center justify-between gap-2">
                <div className="flex items-center gap-3">
                  <div className="p-3 rounded-2xl bg-[#2E6F65]/15 text-[#2E6F65]">
                    <Stethoscope className="w-6 h-6" />
                  </div>
                  <div>
                    <h2 className="text-xl font-extrabold text-[#1E292B]">Doctor Visit Notes</h2>
                    <p className="text-xs text-[#566467]">{t.notBookedNotice}</p>
                  </div>
                </div>
                <button
                  onClick={() => {
                    setPendingDraft({
                      type: 'appointment',
                      data: {
                        doctorOrClinic: 'Primary Health Centre',
                        dateText: 'Tomorrow',
                        timeDisplay: '10:30 AM',
                        reason: 'Follow-up check',
                      },
                      missingField: null,
                    });
                    setIsEditingDraft(true);
                    setActiveTab('home');
                  }}
                  className="min-h-[48px] px-3.5 py-2 rounded-xl bg-[#2E6F65] text-white font-bold text-sm hover:bg-[#23564E] transition"
                >
                  + Add Note
                </button>
              </div>

              <div className="p-3 rounded-xl bg-amber-50 border border-amber-200 text-xs text-amber-950 font-medium">
                Important: These entries are personal notes saved only in this browser to help you remember upcoming visits. SunoSaathi does not book appointments with hospitals or doctors.
              </div>

              {appointments.length === 0 ? (
                <p className="text-sm text-[#606E71] bg-[#FAF6F0] p-4 rounded-2xl">
                  No doctor visit notes saved yet. Tap "+ Add Note" or speak to SunoSaathi.
                </p>
              ) : (
                <div className="flex flex-col gap-3">
                  {appointments.map((appt) => (
                    <div
                      key={appt.id}
                      className="p-4 rounded-2xl bg-[#FAF6F0] border border-[#E3DACB] flex items-start justify-between gap-3"
                    >
                      <div>
                        <span className="inline-block px-2.5 py-0.5 rounded-lg bg-[#D96B43]/15 text-[#B8522E] text-xs font-extrabold mb-1">
                          {appt.dateText} • {appt.timeDisplay} • Personal Note (Unbooked)
                        </span>
                        <h3 className="font-extrabold text-lg text-[#1E292B]">{appt.doctorOrClinic}</h3>
                        <p className="text-sm text-[#4E5C5F] mt-1">{appt.reason}</p>
                      </div>

                      <button
                        onClick={() => setAppointments((prev) => prev.filter((item) => item.id !== appt.id))}
                        aria-label={`Delete note for ${appt.doctorOrClinic}`}
                        className="min-h-[48px] min-w-[48px] p-2.5 rounded-xl bg-white hover:bg-rose-50 border border-[#D8CEBE] text-rose-700 flex items-center justify-center shrink-0 transition"
                      >
                        <Trash2 className="w-5 h-5" />
                      </button>
                    </div>
                  ))}
                </div>
              )}
            </section>
          </div>
        )}

        {/* ===================================================================
            TAB 3: OPT-IN NEARBY CARE & PHARMACIES FINDER
        ==================================================================== */}
        {activeTab === 'nearby' && (
          <section className="bg-white border border-[#E5DDD0] rounded-3xl p-6 sm:p-8 shadow-xs flex flex-col gap-5">
            <div className="flex items-start gap-3">
              <div className="p-3 rounded-2xl bg-[#2E6F65]/15 text-[#2E6F65] shrink-0">
                <MapPin className="w-7 h-7" />
              </div>
              <div>
                <h2 className="text-2xl font-extrabold text-[#1E292B]">Nearby Clinics, Hospitals & Pharmacies</h2>
                <p className="text-sm sm:text-base text-[#4A585B] mt-1">
                  Your privacy comes first: SunoSaathi never accesses your location until you explicitly choose to share it below.
                </p>
              </div>
            </div>

            {locationConsent !== 'granted' ? (
              <div className="bg-[#FAF6F0] border border-[#E2D8C8] rounded-2xl p-6 text-center flex flex-col items-center gap-4">
                <p className="text-base font-semibold text-[#1E292B] max-w-xl">
                  Would you like to share your current device location to open directions to nearby Primary Health Centres (PHCs), hospitals, and pharmacies?
                </p>

                <button
                  onClick={handleRequestLocation}
                  disabled={locationConsent === 'requesting'}
                  className="min-h-[54px] px-6 py-3 rounded-2xl bg-[#2E6F65] hover:bg-[#23564E] text-white font-extrabold text-base flex items-center gap-2 shadow-sm transition"
                >
                  <Navigation className="w-5 h-5" />
                  <span>
                    {locationConsent === 'requesting'
                      ? 'Requesting Browser Permission...'
                      : 'Share Location to Find Nearby Care'}
                  </span>
                </button>

                {locationError && (
                  <p className="text-sm text-amber-900 bg-amber-50 border border-amber-200 px-4 py-2.5 rounded-xl max-w-xl">
                    {locationError}
                  </p>
                )}

                {/* Manual Search Fallback Without Sharing GPS */}
                <div className="w-full max-w-2xl pt-4 border-t border-[#E4DACB] flex flex-col gap-2">
                  <p className="text-xs font-bold uppercase tracking-wider text-[#5A686B]">
                    Or search without sharing GPS location:
                  </p>
                  <div className="grid grid-cols-1 sm:grid-cols-3 gap-2.5">
                    <a
                      href="https://www.google.com/maps/search/primary+health+centre+near+me"
                      target="_blank"
                      rel="noopener noreferrer"
                      className="min-h-[48px] px-4 py-2.5 rounded-xl bg-white hover:bg-[#EFE7DB] border border-[#D8CEBE] font-bold text-sm text-[#1E292B] flex items-center justify-center gap-2"
                    >
                      <MapPin className="w-4 h-4 text-[#2E6F65]" />
                      Govt. PHC / Clinic
                    </a>
                    <a
                      href="https://www.google.com/maps/search/hospital+emergency+near+me"
                      target="_blank"
                      rel="noopener noreferrer"
                      className="min-h-[48px] px-4 py-2.5 rounded-xl bg-white hover:bg-[#EFE7DB] border border-[#D8CEBE] font-bold text-sm text-[#1E292B] flex items-center justify-center gap-2"
                    >
                      <HeartPulse className="w-4 h-4 text-red-600" />
                      24x7 Hospital
                    </a>
                    <a
                      href="https://www.google.com/maps/search/medical+store+pharmacy+near+me"
                      target="_blank"
                      rel="noopener noreferrer"
                      className="min-h-[48px] px-4 py-2.5 rounded-xl bg-white hover:bg-[#EFE7DB] border border-[#D8CEBE] font-bold text-sm text-[#1E292B] flex items-center justify-center gap-2"
                    >
                      <Pill className="w-4 h-4 text-[#D96B43]" />
                      Medical Store
                    </a>
                  </div>
                </div>
              </div>
            ) : (
              <div className="flex flex-col gap-4">
                <div className="p-4 rounded-2xl bg-emerald-50 border border-emerald-200 flex flex-col sm:flex-row sm:items-center justify-between gap-2">
                  <div className="flex items-center gap-2 text-emerald-950 font-bold text-sm">
                    <CheckCircle2 className="w-5 h-5 text-[#2E6F65]" />
                    <span>
                      Location shared for this session ({userCoords.lat}, {userCoords.lng}) — not saved to any server.
                    </span>
                  </div>
                  <button
                    onClick={() => {
                      setLocationConsent('prompt');
                      setUserCoords(null);
                    }}
                    className="text-xs font-bold text-emerald-900 underline self-start sm:self-auto"
                  >
                    Stop sharing location
                  </button>
                </div>

                <div className="grid grid-cols-1 md:grid-cols-3 gap-4">
                  {[
                    {
                      title: 'Nearest Primary Health Centre (PHC)',
                      subtitle: 'General outpatient care & basic diagnostics',
                      query: `https://www.google.com/maps/search/primary+health+centre/@${userCoords.lat},${userCoords.lng},14z`,
                      badge: 'Community Clinic',
                    },
                    {
                      title: 'Nearest 24x7 Emergency Hospital',
                      subtitle: 'Urgent care, ambulance & specialist support',
                      query: `https://www.google.com/maps/search/hospital/@${userCoords.lat},${userCoords.lng},14z`,
                      badge: 'Urgent & Emergency',
                    },
                    {
                      title: 'Nearest Pharmacy / Jan Aushadhi',
                      subtitle: 'Prescription refills & essential medicines',
                      query: `https://www.google.com/maps/search/pharmacy+medical+store/@${userCoords.lat},${userCoords.lng},14z`,
                      badge: 'Pharmacy',
                    },
                  ].map((place, i) => (
                    <div
                      key={i}
                      className="p-5 rounded-2xl bg-[#FAF6F0] border border-[#E2D8C8] flex flex-col justify-between gap-4"
                    >
                      <div>
                        <span className="text-xs font-extrabold uppercase tracking-wider px-2.5 py-0.5 rounded-full bg-[#2E6F65]/15 text-[#2E6F65]">
                          {place.badge}
                        </span>
                        <h3 className="text-lg font-extrabold text-[#1E292B] mt-2">{place.title}</h3>
                        <p className="text-sm text-[#526063] mt-1">{place.subtitle}</p>
                      </div>
                      <a
                        href={place.query}
                        target="_blank"
                        rel="noopener noreferrer"
                        className="min-h-[48px] px-4 py-2.5 rounded-xl bg-[#D96B43] hover:bg-[#c55b35] text-white font-bold text-sm flex items-center justify-center gap-2 transition"
                      >
                        <Navigation className="w-4 h-4" />
                        Open Directions
                      </a>
                    </div>
                  ))}
                </div>
              </div>
            )}
          </section>
        )}

        {/* ===================================================================
            COLLAPSIBLE PROTOTYPE VERIFICATION & SAFETY TESTS DRAWER
        ==================================================================== */}
        <section className="mt-4 bg-white border border-[#E2D8C8] rounded-3xl overflow-hidden">
          <button
            onClick={() => {
              const next = !showTestDrawer;
              setShowTestDrawer(next);
              if (next && testResults.length === 0) {
                runPrototypeVerificationTests();
              }
            }}
            className="w-full min-h-[54px] px-5 py-3.5 flex items-center justify-between text-left hover:bg-[#FAF6F0] transition"
          >
            <div className="flex items-center gap-2.5">
              <FlaskConical className="w-5 h-5 text-[#2E6F65]" />
              <span className="font-extrabold text-sm sm:text-base text-[#1E292B]">
                Prototype Verification, Route Metadata & Safety Self-Tests
              </span>
            </div>
            {showTestDrawer ? <ChevronUp className="w-5 h-5" /> : <ChevronDown className="w-5 h-5" />}
          </button>

          {showTestDrawer && (
            <div className="p-5 border-t border-[#E8DFD1] bg-[#FAF6F0]/60 flex flex-col gap-4">
              <div className="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                <div>
                  <h3 className="font-extrabold text-base text-[#1E292B]">
                    Automated Guardrail & Behavior Checks
                  </h3>
                  <p className="text-xs text-[#546366]">
                    Verifies confirmation/cancel/edit state machine, emergency red-flag escalation, local storage isolation, opt-in location gating, and voice/text fallbacks.
                  </p>
                </div>
                <button
                  onClick={runPrototypeVerificationTests}
                  className="min-h-[48px] px-4 py-2 rounded-xl bg-[#2E6F65] hover:bg-[#23564E] text-white font-bold text-sm flex items-center gap-2 self-start sm:self-auto"
                >
                  <RefreshCw className="w-4 h-4" />
                  Run All Tests
                </button>
              </div>

              <div className="grid grid-cols-1 gap-2.5">
                {testResults.map((tr) => (
                  <div
                    key={tr.id}
                    className="p-3.5 rounded-2xl bg-white border border-[#E2D8C8] flex items-start justify-between gap-3"
                  >
                    <div className="flex items-start gap-2.5">
                      <CheckCircle2 className="w-5 h-5 text-emerald-600 shrink-0 mt-0.5" />
                      <div>
                        <p className="font-bold text-sm text-[#1E292B]">
                          [{tr.id}] {tr.name}
                        </p>
                        <p className="text-xs text-[#58676A] mt-0.5">{tr.details}</p>
                      </div>
                    </div>
                    <span className="px-2.5 py-1 rounded-lg bg-emerald-100 text-emerald-900 font-extrabold text-xs">
                      {tr.passed ? 'PASS' : 'FAIL'}
                    </span>
                  </div>
                ))}
              </div>

              {/* Active Route-Specific Metadata Inspector */}
              <div className="p-4 rounded-2xl bg-white border border-[#E2D8C8]">
                <p className="text-xs font-extrabold uppercase tracking-wider text-[#5A686B] mb-2">
                  Current View Metadata ({currentMeta.id})
                </p>
                <pre className="text-xs text-[#2B393C] overflow-x-auto">
                  {JSON.stringify(currentMeta, null, 2)}
                </pre>
              </div>
            </div>
          )}
        </section>
      </main>

      {/* =====================================================================
          EMERGENCY HELP MODAL (Immediate Local Help & Red-Flag Guidance)
      ====================================================================== */}
      {showEmergencyModal && (
        <div
          role="dialog"
          aria-modal="true"
          aria-labelledby="emergency-modal-title"
          className="fixed inset-0 z-50 bg-black/60 backdrop-blur-xs flex items-center justify-center p-4"
        >
          <div className="bg-white border-4 border-red-600 rounded-3xl max-w-lg w-full p-6 shadow-2xl flex flex-col gap-4">
            <div className="flex items-start justify-between gap-3">
              <div className="flex items-center gap-3">
                <div className="p-3 rounded-2xl bg-red-100 text-red-700">
                  <AlertTriangle className="w-8 h-8" />
                </div>
                <div>
                  <h2 id="emergency-modal-title" className="text-2xl font-extrabold text-red-900">
                    Immediate Emergency Help
                  </h2>
                  <p className="text-sm font-semibold text-red-700">
                    Do not wait for an AI reply in an emergency.
                  </p>
                </div>
              </div>
              <button
                onClick={() => setShowEmergencyModal(false)}
                aria-label="Close emergency dialog"
                className="min-h-[48px] min-w-[48px] p-2 rounded-xl bg-gray-100 hover:bg-gray-200 flex items-center justify-center"
              >
                <X className="w-6 h-6" />
              </button>
            </div>

            <p className="text-base text-[#1E292B] leading-relaxed">
              If you or someone nearby has <strong>chest pain, trouble breathing, heavy bleeding, sudden weakness/slurred speech, or loss of consciousness</strong>, call emergency services immediately or go to the nearest hospital.
            </p>

            <div className="grid grid-cols-1 sm:grid-cols-2 gap-3">
              <a
                href="tel:108"
                className="min-h-[56px] px-4 py-3 rounded-2xl bg-red-600 hover:bg-red-700 text-white font-extrabold text-lg flex items-center justify-center gap-2 shadow"
              >
                <PhoneCall className="w-6 h-6" />
                Call 108 (Ambulance)
              </a>
              <a
                href="tel:112"
                className="min-h-[56px] px-4 py-3 rounded-2xl bg-[#1E292B] hover:bg-black text-white font-extrabold text-lg flex items-center justify-center gap-2 shadow"
              >
                <PhoneCall className="w-6 h-6" />
                Call 112 (Emergency)
              </a>
            </div>

            <button
              onClick={() => {
                setShowEmergencyModal(false);
                setActiveTab('nearby');
              }}
              className="min-h-[48px] px-4 py-2.5 rounded-2xl bg-[#FAF6F0] hover:bg-[#EFE7DB] border border-[#D8CEBE] text-[#1E292B] font-bold text-sm flex items-center justify-center gap-2"
            >
              <MapPin className="w-4 h-4 text-[#2E6F65]" />
              Go to Nearby Hospitals (Opt-In Location)
            </button>
          </div>
        </div>
      )}
    </div>
  );
}
