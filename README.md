import React, { useState, useEffect, useRef } from 'react';
import {
  Sparkles,
  MessageSquare,
  Image as ImageIcon,
  Eye,
  Volume2,
  Wand2,
  Send,
  Copy,
  Download,
  RefreshCw,
  Sliders,
  Zap,
  Play,
  Square,
  Upload,
  Code,
  Check,
  ExternalLink,
  Layers,
  Search,
  FileText,
  HelpCircle,
  Lightbulb,
  Maximize2,
  Trash2,
  Moon,
  Sun,
  ChevronRight,
  Globe,
  SlidersHorizontal,
  Info
} from 'lucide-react';

const apiKey = "";

// Exponential backoff fetch utility
async function fetchWithRetry(url, options, maxRetries = 5) {
  let delay = 1000;
  for (let i = 0; i < maxRetries; i++) {
    try {
      const response = await fetch(url, options);
      if (response.ok) {
        return await response.json();
      }
      if (response.status === 429 || response.status >= 500) {
        throw new Error(`HTTP error ${response.status}`);
      }
      const errJson = await response.json().catch(() => ({}));
      throw new Error(errJson.error?.message || `Request failed (${response.status})`);
    } catch (err) {
      if (i === maxRetries - 1) throw err;
      await new Promise((res) => setTimeout(res, delay));
      delay *= 2;
    }
  }
}

// Convert PCM16 Base64 to playable WAV Data Blob
function pcmToWav(pcmDataB64, sampleRate = 24000) {
  const binaryString = atob(pcmDataB64);
  const len = binaryString.length;
  const bytes = new Uint8Array(len);
  for (let i = 0; i < len; i++) {
    bytes[i] = binaryString.charCodeAt(i);
  }

  const wavHeader = new ArrayBuffer(44);
  const view = new DataView(wavHeader);

  // "RIFF"
  view.setUint8(0, 82); view.setUint8(1, 73); view.setUint8(2, 70); view.setUint8(3, 70);
  view.setUint32(4, 36 + bytes.length, true);
  // "WAVE"
  view.setUint8(8, 87); view.setUint8(9, 65); view.setUint8(10, 86); view.setUint8(11, 69);
  // "fmt "
  view.setUint8(12, 102); view.setUint8(13, 109); view.setUint8(14, 116); view.setUint8(15, 32);
  view.setUint32(16, 16, true); // Subchunk1Size
  view.setUint16(20, 1, true);  // AudioFormat (PCM)
  view.setUint16(22, 1, true);  // Mono
  view.setUint32(24, sampleRate, true);
  view.setUint32(28, sampleRate * 2, true); // ByteRate
  view.setUint16(32, 2, true);  // BlockAlign
  view.setUint16(34, 16, true); // BitsPerSample

  // "data"
  view.setUint8(36, 100); view.setUint8(37, 97); view.setUint8(38, 116); view.setUint8(39, 97);
  view.setUint32(40, bytes.length, true);

  const blob = new Blob([wavHeader, bytes], { type: 'audio/wav' });
  return URL.createObjectURL(blob);
}

// Convert File to Base64
const fileToBase64 = (file) => {
  return new Promise((resolve, reject) => {
    const reader = new FileReader();
    reader.readAsDataURL(file);
    reader.onload = () => {
      const result = reader.result;
      const base64 = result.split(',')[1];
      const mimeType = file.type || 'image/png';
      resolve({ base64, mimeType, dataUrl: result });
    };
    reader.onerror = (error) => reject(error);
  });
};

export default function App() {
  const [activeTab, setActiveTab] = useState('chat');
  const [toast, setToast] = useState(null);

  const showToast = (message, type = 'info') => {
    setToast({ message, type });
    setTimeout(() => setToast(null), 3500);
  };

  const copyToClipboard = (text) => {
    const textarea = document.createElement('textarea');
    textarea.value = text;
    document.body.appendChild(textarea);
    textarea.select();
    try {
      document.execCommand('copy');
      showToast('Copied to clipboard!', 'success');
    } catch (err) {
      showToast('Failed to copy text', 'error');
    }
    document.body.removeChild(textarea);
  };

  return (
    <div className="min-h-screen bg-slate-950 text-slate-100 flex flex-col font-sans selection:bg-indigo-500 selection:text-white">
      {/* Top Navbar */}
      <header className="border-b border-slate-800 bg-slate-900/80 backdrop-blur-md sticky top-0 z-40 px-4 py-3 flex items-center justify-between">
        <div className="flex items-center space-x-3">
          <div className="bg-gradient-to-tr from-indigo-600 to-violet-500 p-2 rounded-xl shadow-lg shadow-indigo-500/20">
            <Sparkles className="w-6 h-6 text-white" />
          </div>
          <div>
            <h1 className="font-bold text-lg bg-gradient-to-r from-white via-slate-200 to-indigo-300 bg-clip-text text-transparent">
              OmniMind Studio
            </h1>
            <p className="text-xs text-slate-400">Next-Gen Multimodal AI Suite</p>
          </div>
        </div>

        {/* Tab Selector Buttons */}
        <div className="hidden md:flex items-center space-x-1 bg-slate-800/80 p-1 rounded-xl border border-slate-700/60">
          <button
            onClick={() => setActiveTab('chat')}
            className={`flex items-center space-x-2 px-4 py-2 rounded-lg text-sm font-medium transition-all ${
              activeTab === 'chat'
                ? 'bg-indigo-600 text-white shadow-md'
                : 'text-slate-400 hover:text-slate-200 hover:bg-slate-700/50'
            }`}
          >
            <MessageSquare className="w-4 h-4" />
            <span>Assistant & Chat</span>
          </button>
          <button
            onClick={() => setActiveTab('image')}
            className={`flex items-center space-x-2 px-4 py-2 rounded-lg text-sm font-medium transition-all ${
              activeTab === 'image'
                ? 'bg-indigo-600 text-white shadow-md'
                : 'text-slate-400 hover:text-slate-200 hover:bg-slate-700/50'
            }`}
          >
            <ImageIcon className="w-4 h-4" />
            <span>Image Studio</span>
          </button>
          <button
            onClick={() => setActiveTab('vision')}
            className={`flex items-center space-x-2 px-4 py-2 rounded-lg text-sm font-medium transition-all ${
              activeTab === 'vision'
                ? 'bg-indigo-600 text-white shadow-md'
                : 'text-slate-400 hover:text-slate-200 hover:bg-slate-700/50'
            }`}
          >
            <Eye className="w-4 h-4" />
            <span>Vision Inspector</span>
          </button>
          <button
            onClick={() => setActiveTab('voice')}
            className={`flex items-center space-x-2 px-4 py-2 rounded-lg text-sm font-medium transition-all ${
              activeTab === 'voice'
                ? 'bg-indigo-600 text-white shadow-md'
                : 'text-slate-400 hover:text-slate-200 hover:bg-slate-700/50'
            }`}
          >
            <Volume2 className="w-4 h-4" />
            <span>Voice Studio</span>
          </button>
        </div>

        <div className="flex items-center space-x-2">
          <span className="inline-flex items-center px-2.5 py-1 rounded-full text-xs font-medium bg-emerald-500/10 text-emerald-400 border border-emerald-500/20">
            <span className="w-2 h-2 rounded-full bg-emerald-400 animate-pulse mr-1.5"></span>
            Gemini Powered
          </span>
        </div>
      </header>

      {/* Mobile Navigation Bar */}
      <div className="md:hidden flex bg-slate-900 border-b border-slate-800 px-2 py-2 overflow-x-auto gap-1">
        {[
          { id: 'chat', label: 'Chat', icon: MessageSquare },
          { id: 'image', label: 'Image', icon: ImageIcon },
          { id: 'vision', label: 'Vision', icon: Eye },
          { id: 'voice', label: 'Voice', icon: Volume2 }
        ].map((tab) => {
          const Icon = tab.icon;
          return (
            <button
              key={tab.id}
              onClick={() => setActiveTab(tab.id)}
              className={`flex-1 min-w-[70px] flex items-center justify-center space-x-1.5 py-2 px-3 rounded-lg text-xs font-medium ${
                activeTab === tab.id
                  ? 'bg-indigo-600 text-white'
                  : 'text-slate-400 hover:bg-slate-800'
              }`}
            >
              <Icon className="w-3.5 h-3.5" />
              <span>{tab.label}</span>
            </button>
          );
        })}
      </div>

      {/* Main Container */}
      <main className="flex-1 flex flex-col p-4 md:p-6 max-w-7xl w-full mx-auto overflow-hidden">
        {activeTab === 'chat' && <ChatTab copyToClipboard={copyToClipboard} showToast={showToast} />}
        {activeTab === 'image' && <ImageTab copyToClipboard={copyToClipboard} showToast={showToast} />}
        {activeTab === 'vision' && <VisionTab copyToClipboard={copyToClipboard} showToast={showToast} />}
        {activeTab === 'voice' && <VoiceTab showToast={showToast} />}
      </main>

      {/* Notification Toast */}
      {toast && (
        <div className="fixed bottom-5 right-5 z-50 flex items-center space-x-2 px-4 py-3 rounded-xl bg-slate-800 border border-slate-700 text-white shadow-2xl animate-fade-in">
          {toast.type === 'error' ? (
            <div className="p-1 rounded-full bg-rose-500/20 text-rose-400">
              <Zap className="w-4 h-4" />
            </div>
          ) : (
            <div className="p-1 rounded-full bg-emerald-500/20 text-emerald-400">
              <Check className="w-4 h-4" />
            </div>
          )}
          <span className="text-sm font-medium">{toast.message}</span>
        </div>
      )}
    </div>
  );
}

/* =========================================================================
   TAB 1: ASSISTANT & CHAT
   ========================================================================= */
function ChatTab({ copyToClipboard, showToast }) {
  const [messages, setMessages] = useState([
    {
      id: 1,
      sender: 'ai',
      text: "Hello! I'm your AI assistant powered by Gemini 2.5 Flash. I can draft content, write code, answer complex queries, and even search the web in real time. How can I help you today?",
      groundingSources: []
    }
  ]);
  const [input, setInput] = useState('');
  const [isLoading, setIsLoading] = useState(false);
  const [enableGrounding, setEnableGrounding] = useState(true);
  const [persona, setPersona] = useState('general');
  const [playingAudioId, setPlayingAudioId] = useState(null);
  const audioRef = useRef(null);
  const messagesEndRef = useRef(null);

  const personas = {
    general: { name: 'General Assistant', prompt: 'You are a helpful, clear, and intelligent AI assistant.' },
    coder: { name: 'Code Architect', prompt: 'You are an expert software developer and architect. Provide clean, well-commented code.' },
    creative: { name: 'Creative Writer', prompt: 'You are an imaginative storyteller and copywriter with vivid expression.' },
    analyst: { name: 'Data & Science Tutor', prompt: 'You are a rigorous scientific tutor and data strategist. Break down complex topics simply.' }
  };

  const scrollToBottom = () => {
    messagesEndRef.current?.scrollIntoView({ behavior: 'smooth' });
  };

  useEffect(() => {
    scrollToBottom();
  }, [messages, isLoading]);

  const handleSend = async (customText = null) => {
    const textToSend = customText || input;
    if (!textToSend.trim() || isLoading) return;

    const userMessage = { id: Date.now(), sender: 'user', text: textToSend };
    setMessages((prev) => [...prev, userMessage]);
    if (!customText) setInput('');
    setIsLoading(true);

    try {
      const payload = {
        contents: [{ parts: [{ text: textToSend }] }],
        systemInstruction: { parts: [{ text: personas[persona].prompt }] }
      };

      if (enableGrounding) {
        payload.tools = [{ google_search: {} }];
      }

      const res = await fetchWithRetry(
        `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=${apiKey}`,
        {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify(payload)
        }
      );

      const responseText = res.candidates?.[0]?.content?.parts?.[0]?.text || 'No response generated.';
      const groundingMetadata = res.candidates?.[0]?.groundingMetadata;
      const sources = groundingMetadata?.groundingAttributions?.map((a) => ({
        uri: a.web?.uri,
        title: a.web?.title || 'Web Source'
      })).filter(s => s.uri) || [];

      setMessages((prev) => [
        ...prev,
        {
          id: Date.now() + 1,
          sender: 'ai',
          text: responseText,
          groundingSources: sources
        }
      ]);
    } catch (err) {
      showToast(err.message || 'Error communicating with AI', 'error');
    } finally {
      setIsLoading(false);
    }
  };

  const handleSpeakMessage = async (msgId, text) => {
    if (playingAudioId === msgId) {
      if (audioRef.current) {
        audioRef.current.pause();
        setPlayingAudioId(null);
      }
      return;
    }

    try {
      showToast('Generating speech...', 'info');
      // Limit text length for TTS request
      const cleanText = text.replace(/```[\s\S]*?```/g, 'Code block omitted.').slice(0, 400);

      const payload = {
        contents: [{ parts: [{ text: cleanText }] }],
        generationConfig: {
          responseModalities: ["AUDIO"],
          speechConfig: {
            voiceConfig: { prebuiltVoiceConfig: { voiceName: "Zephyr" } }
          }
        },
        model: "gemini-2.5-flash-preview-tts"
      };

      const res = await fetchWithRetry(
        `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-tts:generateContent?key=${apiKey}`,
        {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify(payload)
        }
      );

      const audioB64 = res.candidates?.[0]?.content?.parts?.[0]?.inlineData?.data;
      if (!audioB64) throw new Error('No audio returned');

      const wavUrl = pcmToWav(audioB64, 24000);
      if (audioRef.current) {
        audioRef.current.pause();
      }
      const audio = new Audio(wavUrl);
      audioRef.current = audio;
      setPlayingAudioId(msgId);

      audio.play();
      audio.onended = () => setPlayingAudioId(null);
    } catch (err) {
      showToast('Speech synthesis failed: ' + err.message, 'error');
    }
  };

  return (
    <div className="flex-1 flex flex-col md:flex-row gap-4 h-[calc(100vh-140px)] min-h-[500px]">
      {/* Sidebar Controls */}
      <div className="w-full md:w-72 bg-slate-900 border border-slate-800 rounded-2xl p-4 flex flex-col justify-between space-y-4">
        <div className="space-y-4">
          <h2 className="text-sm font-semibold text-slate-300 uppercase tracking-wider flex items-center gap-2">
            <SlidersHorizontal className="w-4 h-4 text-indigo-400" /> Options
          </h2>

          {/* Persona selector */}
          <div className="space-y-2">
            <label className="text-xs text-slate-400 font-medium">Assistant Mode</label>
            <div className="grid grid-cols-1 gap-1.5">
              {Object.entries(personas).map(([key, item]) => (
                <button
                  key={key}
                  onClick={() => setPersona(key)}
                  className={`text-left px-3 py-2 rounded-xl text-xs font-medium transition-all ${
                    persona === key
                      ? 'bg-indigo-600/20 text-indigo-300 border border-indigo-500/40'
                      : 'bg-slate-800/50 text-slate-400 hover:bg-slate-800 hover:text-slate-200'
                  }`}
                >
                  {item.name}
                </button>
              ))}
            </div>
          </div>

          {/* Grounding Toggle */}
          <div className="p-3 bg-slate-800/50 rounded-xl border border-slate-700/50 flex items-center justify-between">
            <div className="flex items-center space-x-2">
              <Globe className="w-4 h-4 text-indigo-400" />
              <div>
                <p className="text-xs font-medium text-slate-200">Google Search</p>
                <p className="text-[10px] text-slate-400">Live web knowledge</p>
              </div>
            </div>
            <button
              onClick={() => setEnableGrounding(!enableGrounding)}
              className={`w-10 h-6 flex items-center rounded-full p-1 transition-colors ${
                enableGrounding ? 'bg-indigo-600 justify-end' : 'bg-slate-700 justify-start'
              }`}
            >
              <span className="w-4 h-4 bg-white rounded-full shadow-md"></span>
            </button>
          </div>

          {/* Starter Prompts */}
          <div className="space-y-2">
            <label className="text-xs text-slate-400 font-medium">Quick Ideas</label>
            <div className="space-y-1.5">
              {[
                "Design a clean React UI layout strategy",
                "Explain Quantum Computing in 3 bullet points",
                "Draft a launching social post for an AI App"
              ].map((prompt, idx) => (
                <button
                  key={idx}
                  onClick={() => handleSend(prompt)}
                  className="w-full text-left p-2 rounded-lg bg-slate-800/40 hover:bg-slate-800 text-[11px] text-slate-300 border border-slate-700/40 transition-colors flex items-center justify-between group"
                >
                  <span className="truncate">{prompt}</span>
                  <ChevronRight className="w-3 h-3 text-slate-500 group-hover:text-indigo-400 shrink-0" />
                </button>
              ))}
            </div>
          </div>
        </div>

        <button
          onClick={() => setMessages([messages[0]])}
          className="w-full py-2 px-3 rounded-xl bg-slate-800 hover:bg-rose-950/40 hover:text-rose-400 text-slate-400 border border-slate-700 text-xs font-medium flex items-center justify-center space-x-2 transition-colors"
        >
          <Trash2 className="w-3.5 h-3.5" />
          <span>Clear Conversation</span>
        </button>
      </div>

      {/* Main Chat Area */}
      <div className="flex-1 bg-slate-900 border border-slate-800 rounded-2xl flex flex-col overflow-hidden">
        {/* Messages Feed */}
        <div className="flex-1 p-4 overflow-y-auto space-y-4">
          {messages.map((msg) => (
            <div
              key={msg.id}
              className={`flex flex-col ${msg.sender === 'user' ? 'items-end' : 'items-start'}`}
            >
              <div
                className={`max-w-[85%] rounded-2xl p-4 shadow-md ${
                  msg.sender === 'user'
                    ? 'bg-indigo-600 text-white rounded-tr-none'
                    : 'bg-slate-800 text-slate-100 border border-slate-700/60 rounded-tl-none'
                }`}
              >
                <div className="whitespace-pre-wrap text-sm leading-relaxed font-sans">
                  {msg.text}
                </div>

                {/* Grounding Sources */}
                {msg.groundingSources && msg.groundingSources.length > 0 && (
                  <div className="mt-3 pt-3 border-t border-slate-700/60">
                    <p className="text-[11px] font-semibold text-slate-400 flex items-center gap-1 mb-1.5">
                      <Search className="w-3 h-3 text-indigo-400" /> Sources Grounding:
                    </p>
                    <div className="flex flex-wrap gap-1.5">
                      {msg.groundingSources.map((src, idx) => (
                        <a
                          key={idx}
                          href={src.uri}
                          target="_blank"
                          rel="noreferrer"
                          className="inline-flex items-center space-x-1 text-[10px] bg-slate-900/80 hover:bg-slate-900 text-indigo-300 px-2 py-1 rounded-md border border-slate-700 transition-colors"
                        >
                          <span className="truncate max-w-[150px]">{src.title}</span>
                          <ExternalLink className="w-2.5 h-2.5 ml-0.5" />
                        </a>
                      ))}
                    </div>
                  </div>
                )}
              </div>

              {/* Message Actions */}
              {msg.sender === 'ai' && (
                <div className="flex items-center space-x-2 mt-1.5 ml-1">
                  <button
                    onClick={() => copyToClipboard(msg.text)}
                    className="p-1 rounded-md hover:bg-slate-800 text-slate-400 hover:text-slate-200 transition-colors"
                    title="Copy message"
                  >
                    <Copy className="w-3.5 h-3.5" />
                  </button>
                  <button
                    onClick={() => handleSpeakMessage(msg.id, msg.text)}
                    className={`p-1 rounded-md hover:bg-slate-800 transition-colors ${
                      playingAudioId === msg.id ? 'text-indigo-400 animate-pulse' : 'text-slate-400 hover:text-slate-200'
                    }`}
                    title="Listen to message"
                  >
                    <Volume2 className="w-3.5 h-3.5" />
                  </button>
                </div>
              )}
            </div>
          ))}

          {isLoading && (
            <div className="flex items-start space-x-2">
              <div className="bg-slate-800 border border-slate-700 p-4 rounded-2xl rounded-tl-none flex items-center space-x-3">
                <div className="flex space-x-1">
                  <div className="w-2 h-2 rounded-full bg-indigo-500 animate-bounce"></div>
                  <div className="w-2 h-2 rounded-full bg-indigo-500 animate-bounce [animation-delay:0.2s]"></div>
                  <div className="w-2 h-2 rounded-full bg-indigo-500 animate-bounce [animation-delay:0.4s]"></div>
                </div>
                <span className="text-xs text-slate-400 font-medium">Generating response...</span>
              </div>
            </div>
          )}
          <div ref={messagesEndRef} />
        </div>

        {/* Input Bar */}
        <div className="p-3 bg-slate-900/90 border-t border-slate-800">
          <form
            onSubmit={(e) => {
              e.preventDefault();
              handleSend();
            }}
            className="flex items-center space-x-2"
          >
            <input
              type="text"
              value={input}
              onChange={(e) => setInput(e.target.value)}
              placeholder="Ask anything or generate ideas..."
              className="flex-1 bg-slate-800/80 text-white placeholder-slate-500 text-sm rounded-xl px-4 py-3 focus:outline-none focus:ring-2 focus:ring-indigo-500 border border-slate-700/60"
            />
            <button
              type="submit"
              disabled={isLoading || !input.trim()}
              className="p-3 rounded-xl bg-indigo-600 hover:bg-indigo-500 disabled:opacity-50 text-white font-medium transition-all shadow-md flex items-center justify-center shrink-0"
            >
              <Send className="w-4 h-4" />
            </button>
          </form>
        </div>
      </div>
    </div>
  );
}

/* =========================================================================
   TAB 2: IMAGE STUDIO (GENERATE & EDIT)
   ========================================================================= */
function ImageTab({ copyToClipboard, showToast }) {
  const [mode, setMode] = useState('generate'); // 'generate' | 'edit'
  const [prompt, setPrompt] = useState('');
  const [stylePreset, setStylePreset] = useState('Cyberpunk Neon');
  const [aspectRatio, setAspectRatio] = useState('1:1');
  const [isGenerating, setIsGenerating] = useState(false);
  const [generatedImages, setGeneratedImages] = useState([]);
  const [selectedImage, setSelectedImage] = useState(null);

  // Edit mode state
  const [editImageFile, setEditImageFile] = useState(null);
  const [editImageBase64, setEditImageBase64] = useState(null);

  const stylePresets = [
    'Cyberpunk Neon',
    'Photorealistic 8K',
    'Digital Anime',
    '3D Isometric Render',
    'Watercolor Painting',
    'Minimalist Vector'
  ];

  const handleEnhancePrompt = async () => {
    if (!prompt.trim()) return;
    try {
      showToast('Enhancing prompt with Gemini...', 'info');
      const payload = {
        contents: [{ parts: [{ text: `Expand this image prompt into a detailed, highly aesthetic diffusion prompt: "${prompt}". Keep under 40 words.` }] }]
      };
      const res = await fetchWithRetry(
        `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=${apiKey}`,
        {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify(payload)
        }
      );
      const enhanced = res.candidates?.[0]?.content?.parts?.[0]?.text;
      if (enhanced) {
        setPrompt(enhanced.trim());
        showToast('Prompt enhanced!', 'success');
      }
    } catch (err) {
      showToast('Failed to enhance prompt', 'error');
    }
  };

  const handleGenerate = async () => {
    if (!prompt.trim() || isGenerating) return;
    setIsGenerating(true);

    try {
      if (mode === 'generate') {
        const fullPrompt = `${prompt}, ${stylePreset} style, highly detailed, masterpieces, 8k quality`;
        const payload = {
          instances: [{ prompt: fullPrompt }],
          parameters: { sampleCount: 1, aspectRatio: aspectRatio }
        };

        const res = await fetchWithRetry(
          `https://generativelanguage.googleapis.com/v1beta/models/imagen-4.0-generate-001:predict?key=${apiKey}`,
          {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify(payload)
          }
        );

        const bytes = res.predictions?.[0]?.bytesBase64Encoded;
        if (!bytes) throw new Error('Failed to generate image bytes.');

        const imageUrl = `data:image/png;base64,${bytes}`;
        const newImg = {
          id: Date.now(),
          url: imageUrl,
          prompt: fullPrompt,
          mode: 'Text-to-Image'
        };

        setGeneratedImages((prev) => [newImg, ...prev]);
        setSelectedImage(newImg);
        showToast('Image generated successfully!', 'success');
      } else {
        // Edit / Image-to-Image mode using gemini-2.5-flash-image-preview
        if (!editImageBase64) {
          showToast('Please upload a base image to edit first.', 'error');
          setIsGenerating(false);
          return;
        }

        const payload = {
          contents: [
            {
              parts: [
                { text: `Modify this image according to these instructions: ${prompt}` },
                { inlineData: { mimeType: editImageBase64.mimeType, data: editImageBase64.base64 } }
              ]
            }
          ],
          generationConfig: { responseModalities: ['TEXT', 'IMAGE'] }
        };

        const res = await fetchWithRetry(
          `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-image-preview:generateContent?key=${apiKey}`,
          {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify(payload)
          }
        );

        const resultBase64 = res.candidates?.[0]?.content?.parts?.find((p) => p.inlineData)?.inlineData?.data;
        if (!resultBase64) throw new Error('No modified image returned from Gemini.');

        const imageUrl = `data:image/png;base64,${resultBase64}`;
        const newImg = {
          id: Date.now(),
          url: imageUrl,
          prompt: `Edited: ${prompt}`,
          mode: 'Image Edit'
        };

        setGeneratedImages((prev) => [newImg, ...prev]);
        setSelectedImage(newImg);
        showToast('Image modified successfully!', 'success');
      }
    } catch (err) {
      showToast(err.message || 'Image generation failed', 'error');
    } finally {
      setIsGenerating(false);
    }
  };

  const handleImageUpload = async (e) => {
    const file = e.target.files[0];
    if (file) {
      const data = await fileToBase64(file);
      setEditImageFile(file);
      setEditImageBase64(data);
    }
  };

  return (
    <div className="flex-1 flex flex-col md:flex-row gap-6 h-[calc(100vh-140px)] overflow-hidden">
      {/* Control Panel */}
      <div className="w-full md:w-96 bg-slate-900 border border-slate-800 rounded-2xl p-5 flex flex-col overflow-y-auto space-y-5">
        <div className="flex items-center justify-between border-b border-slate-800 pb-3">
          <h2 className="font-semibold text-slate-200 text-sm flex items-center gap-2">
            <Wand2 className="w-4 h-4 text-indigo-400" /> Creation Studio
          </h2>

          {/* Mode switch */}
          <div className="flex bg-slate-800 p-1 rounded-xl">
            <button
              onClick={() => setMode('generate')}
              className={`px-3 py-1 rounded-lg text-xs font-medium transition-all ${
                mode === 'generate' ? 'bg-indigo-600 text-white' : 'text-slate-400'
              }`}
            >
              Generate
            </button>
            <button
              onClick={() => setMode('edit')}
              className={`px-3 py-1 rounded-lg text-xs font-medium transition-all ${
                mode === 'edit' ? 'bg-indigo-600 text-white' : 'text-slate-400'
              }`}
            >
              Edit Image
            </button>
          </div>
        </div>

        {/* Edit Base Image Uploader if in edit mode */}
        {mode === 'edit' && (
          <div className="space-y-2">
            <label className="text-xs font-medium text-slate-300">Base Image</label>
            <div className="relative border-2 border-dashed border-slate-700 hover:border-indigo-500/50 rounded-xl p-4 text-center cursor-pointer transition-colors bg-slate-800/40">
              <input
                type="file"
                accept="image/*"
                onChange={handleImageUpload}
                className="absolute inset-0 w-full h-full opacity-0 cursor-pointer"
              />
              {editImageBase64 ? (
                <div className="flex items-center justify-between">
                  <img
                    src={editImageBase64.dataUrl}
                    alt="Upload preview"
                    className="w-12 h-12 rounded-lg object-cover border border-slate-700"
                  />
                  <span className="text-xs text-slate-300 truncate max-w-[180px]">
                    {editImageFile?.name || 'Selected Image'}
                  </span>
                  <button
                    type="button"
                    onClick={(e) => {
                      e.stopPropagation();
                      setEditImageBase64(null);
                    }}
                    className="text-xs text-rose-400 hover:underline"
                  >
                    Remove
                  </button>
                </div>
              ) : (
                <div className="flex flex-col items-center space-y-1">
                  <Upload className="w-6 h-6 text-slate-400" />
                  <span className="text-xs text-slate-300 font-medium">Click or drop base image</span>
                  <span className="text-[10px] text-slate-500">PNG or JPG up to 10MB</span>
                </div>
              )}
            </div>
          </div>
        )}

        {/* Prompt Input */}
        <div className="space-y-2">
          <div className="flex items-center justify-between">
            <label className="text-xs font-medium text-slate-300">
              {mode === 'generate' ? 'Image Prompt' : 'Editing Instructions'}
            </label>
            <button
              onClick={handleEnhancePrompt}
              className="text-[11px] text-indigo-400 hover:text-indigo-300 flex items-center space-x-1"
            >
              <Sparkles className="w-3 h-3" />
              <span>Enhance</span>
            </button>
          </div>
          <textarea
            value={prompt}
            onChange={(e) => setPrompt(e.target.value)}
            placeholder={
              mode === 'generate'
                ? 'e.g. A futuristic cyberpunk city floating above neon clouds at twilight...'
                : 'e.g. Add glowing sunglasses and turn the background into a cosmic galaxy...'
            }
            rows={4}
            className="w-full bg-slate-800/80 text-white placeholder-slate-500 text-xs rounded-xl p-3 focus:outline-none focus:ring-2 focus:ring-indigo-500 border border-slate-700/60 resize-none"
          />
        </div>

        {/* Style Preset Selector */}
        {mode === 'generate' && (
          <div className="space-y-2">
            <label className="text-xs font-medium text-slate-300">Artistic Style</label>
            <div className="grid grid-cols-2 gap-2">
              {stylePresets.map((style) => (
                <button
                  key={style}
                  onClick={() => setStylePreset(style)}
                  className={`p-2 rounded-xl text-left text-xs font-medium border transition-all ${
                    stylePreset === style
                      ? 'bg-indigo-600/20 text-indigo-300 border-indigo-500/50'
                      : 'bg-slate-800/40 text-slate-400 border-slate-700/40 hover:bg-slate-800'
                  }`}
                >
                  {style}
                </button>
              ))}
            </div>
          </div>
        )}

        {/* Generate Action Button */}
        <button
          onClick={handleGenerate}
          disabled={isGenerating || !prompt.trim()}
          className="w-full py-3 px-4 rounded-xl bg-gradient-to-r from-indigo-600 to-violet-600 hover:from-indigo-500 hover:to-violet-500 disabled:opacity-50 text-white font-medium text-xs flex items-center justify-center space-x-2 shadow-lg shadow-indigo-600/25 transition-all mt-auto"
        >
          {isGenerating ? (
            <>
              <RefreshCw className="w-4 h-4 animate-spin" />
              <span>Generating Visual...</span>
            </>
          ) : (
            <>
              <Wand2 className="w-4 h-4" />
              <span>{mode === 'generate' ? 'Generate Image' : 'Apply Modification'}</span>
            </>
          )}
        </button>
      </div>

      {/* Main Preview Area */}
      <div className="flex-1 bg-slate-900 border border-slate-800 rounded-2xl p-5 flex flex-col justify-between overflow-hidden">
        {selectedImage ? (
          <div className="flex-1 flex flex-col items-center justify-center relative overflow-hidden group">
            <img
              src={selectedImage.url}
              alt="Generated visual"
              className="max-h-[80%] max-w-full rounded-2xl object-contain shadow-2xl border border-slate-800"
            />

            <div className="mt-4 p-3 bg-slate-800/80 backdrop-blur-md rounded-xl border border-slate-700/60 max-w-xl w-full flex items-center justify-between">
              <div className="truncate mr-4">
                <span className="text-[10px] font-semibold text-indigo-400 uppercase tracking-wider block">
                  {selectedImage.mode}
                </span>
                <p className="text-xs text-slate-200 truncate">{selectedImage.prompt}</p>
              </div>

              <div className="flex items-center space-x-2 shrink-0">
                <a
                  href={selectedImage.url}
                  download="omnimind-art.png"
                  className="p-2 rounded-lg bg-indigo-600 hover:bg-indigo-500 text-white transition-colors"
                  title="Download Image"
                >
                  <Download className="w-4 h-4" />
                </a>
              </div>
            </div>
          </div>
        ) : (
          <div className="flex-1 flex flex-col items-center justify-center text-center p-8 border-2 border-dashed border-slate-800 rounded-2xl">
            <div className="p-4 rounded-2xl bg-indigo-500/10 text-indigo-400 mb-3">
              <ImageIcon className="w-8 h-8" />
            </div>
            <h3 className="font-semibold text-slate-300 text-sm">No Image Rendered Yet</h3>
            <p className="text-xs text-slate-500 max-w-sm mt-1">
              Enter a creative prompt or upload an existing photo to transform it into AI artwork.
            </p>
          </div>
        )}

        {/* Generated Gallery Strip */}
        {generatedImages.length > 0 && (
          <div className="mt-4 pt-4 border-t border-slate-800">
            <p className="text-xs font-medium text-slate-400 mb-2">Recent Generations</p>
            <div className="flex space-x-3 overflow-x-auto pb-2">
              {generatedImages.map((img) => (
                <button
                  key={img.id}
                  onClick={() => setSelectedImage(img)}
                  className={`relative rounded-xl overflow-hidden shrink-0 border-2 transition-all ${
                    selectedImage?.id === img.id ? 'border-indigo-500 scale-105' : 'border-slate-800 hover:border-slate-700'
                  }`}
                >
                  <img src={img.url} alt="Thumbnail" className="w-16 h-16 object-cover" />
                </button>
              ))}
            </div>
          </div>
        )}
      </div>
    </div>
  );
}

/* =========================================================================
   TAB 3: VISION INSPECTOR
   ========================================================================= */
function VisionTab({ copyToClipboard, showToast }) {
  const [imageFile, setImageFile] = useState(null);
  const [imageBase64, setImageBase64] = useState(null);
  const [analysis, setAnalysis] = useState('');
  const [isAnalyzing, setIsAnalyzing] = useState(false);
  const [task, setTask] = useState('describe');

  const sampleImages = [
    {
      name: 'UI Mockup',
      url: 'https://images.unsplash.com/photo-1618005182384-a83a8bd57fbe?w=500&auto=format&fit=crop&q=60'
    },
    {
      name: 'Chart & Data',
      url: 'https://images.unsplash.com/photo-1551288049-bebda4e38f71?w=500&auto=format&fit=crop&q=60'
    }
  ];

  const handleFileUpload = async (e) => {
    const file = e.target.files[0];
    if (file) {
      const data = await fileToBase64(file);
      setImageFile(file);
      setImageBase64(data);
      setAnalysis('');
    }
  };

  const handleAnalyze = async () => {
    if (!imageBase64 || isAnalyzing) return;
    setIsAnalyzing(true);

    const taskPrompts = {
      describe: "Provide a detailed visual analysis of this image including subject, layout, aesthetic style, and mood.",
      ocr: "Extract all visible text from this image exactly as written.",
      code: "If this image shows a UI design or wireframe, generate clean HTML/Tailwind CSS code to recreate it.",
      critique: "Act as a design critic. Review the typography, composition, colors, and balance of this visual."
    };

    try {
      const payload = {
        contents: [
          {
            role: "user",
            parts: [
              { text: taskPrompts[task] },
              { inlineData: { mimeType: imageBase64.mimeType, data: imageBase64.base64 } }
            ]
          }
        ]
      };

      const res = await fetchWithRetry(
        `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=${apiKey}`,
        {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify(payload)
        }
      );

      const resultText = res.candidates?.[0]?.content?.parts?.[0]?.text || "No analysis generated.";
      setAnalysis(resultText);
      showToast('Visual analysis completed!', 'success');
    } catch (err) {
      showToast(err.message || 'Analysis failed', 'error');
    } finally {
      setIsAnalyzing(false);
    }
  };

  return (
    <div className="flex-1 flex flex-col md:flex-row gap-6 h-[calc(100vh-140px)] overflow-hidden">
      {/* Upload & Setup Sidebar */}
      <div className="w-full md:w-80 bg-slate-900 border border-slate-800 rounded-2xl p-5 flex flex-col space-y-5">
        <h2 className="font-semibold text-slate-200 text-sm flex items-center gap-2">
          <Eye className="w-4 h-4 text-indigo-400" /> Vision Workspace
        </h2>

        {/* Dropzone */}
        <div className="relative border-2 border-dashed border-slate-700 hover:border-indigo-500/50 rounded-2xl p-5 text-center cursor-pointer transition-all bg-slate-800/30">
          <input
            type="file"
            accept="image/*"
            onChange={handleFileUpload}
            className="absolute inset-0 w-full h-full opacity-0 cursor-pointer"
          />
          {imageBase64 ? (
            <div className="flex flex-col items-center">
              <img
                src={imageBase64.dataUrl}
                alt="Upload preview"
                className="max-h-40 rounded-xl object-contain border border-slate-700 shadow-md mb-2"
              />
              <span className="text-xs text-slate-300 font-medium truncate max-w-[200px]">
                {imageFile?.name || 'Selected Graphic'}
              </span>
            </div>
          ) : (
            <div className="flex flex-col items-center space-y-2 py-4">
              <div className="p-3 bg-indigo-500/10 text-indigo-400 rounded-xl">
                <Upload className="w-5 h-5" />
              </div>
              <span className="text-xs text-slate-300 font-medium">Upload Image or Diagram</span>
              <span className="text-[10px] text-slate-500">Supports PNG, JPG, WebP</span>
            </div>
          )}
        </div>

        {/* Mode Selector */}
        <div className="space-y-2">
          <label className="text-xs font-medium text-slate-300">Analysis Goal</label>
          <div className="grid grid-cols-1 gap-1.5">
            {[
              { id: 'describe', label: 'Full Description & Scene', icon: FileText },
              { id: 'ocr', label: 'Text Extraction (OCR)', icon: Search },
              { id: 'code', label: 'UI Mockup to Code', icon: Code },
              { id: 'critique', label: 'Aesthetic & Design Review', icon: Lightbulb }
            ].map((item) => {
              const Icon = item.icon;
              return (
                <button
                  key={item.id}
                  onClick={() => setTask(item.id)}
                  className={`flex items-center space-x-2.5 p-2.5 rounded-xl text-xs font-medium border transition-all text-left ${
                    task === item.id
                      ? 'bg-indigo-600/20 text-indigo-300 border-indigo-500/40'
                      : 'bg-slate-800/40 text-slate-400 border-slate-700/40 hover:bg-slate-800'
                  }`}
                >
                  <Icon className="w-3.5 h-3.5 shrink-0" />
                  <span>{item.label}</span>
                </button>
              );
            })}
          </div>
        </div>

        {/* Run Button */}
        <button
          onClick={handleAnalyze}
          disabled={!imageBase64 || isAnalyzing}
          className="w-full py-3 px-4 rounded-xl bg-indigo-600 hover:bg-indigo-500 disabled:opacity-50 text-white font-medium text-xs flex items-center justify-center space-x-2 shadow-lg transition-all mt-auto"
        >
          {isAnalyzing ? (
            <>
              <RefreshCw className="w-4 h-4 animate-spin" />
              <span>Analyzing Visual...</span>
            </>
          ) : (
            <>
              <Eye className="w-4 h-4" />
              <span>Inspect Image</span>
            </>
          )}
        </button>
      </div>

      {/* Analysis Output Window */}
      <div className="flex-1 bg-slate-900 border border-slate-800 rounded-2xl p-5 flex flex-col overflow-hidden">
        <div className="flex items-center justify-between border-b border-slate-800 pb-3 mb-4">
          <h3 className="text-xs font-semibold uppercase tracking-wider text-slate-400 flex items-center gap-2">
            <Info className="w-4 h-4 text-indigo-400" /> Insight Breakdown
          </h3>
          {analysis && (
            <button
              onClick={() => copyToClipboard(analysis)}
              className="px-3 py-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 text-xs text-slate-300 flex items-center space-x-1 transition-colors"
            >
              <Copy className="w-3 h-3" />
              <span>Copy Report</span>
            </button>
          )}
        </div>

        <div className="flex-1 overflow-y-auto pr-2">
          {analysis ? (
            <div className="text-sm text-slate-200 leading-relaxed font-sans whitespace-pre-wrap bg-slate-800/40 p-4 rounded-xl border border-slate-700/50">
              {analysis}
            </div>
          ) : (
            <div className="h-full flex flex-col items-center justify-center text-center p-6 text-slate-500">
              <Eye className="w-8 h-8 mb-2 opacity-40 text-indigo-400" />
              <p className="text-xs">Upload an image on the left to run AI inspection.</p>
            </div>
          )}
        </div>
      </div>
    </div>
  );
}

/* =========================================================================
   TAB 4: VOICE STUDIO (TTS)
   ========================================================================= */
function VoiceTab({ showToast }) {
  const [text, setText] = useState(
    "Welcome to OmniMind Voice Studio. Powered by Gemini, I can speak in natural tones, custom emotions, and multiple clear voices."
  );
  const [voice, setVoice] = useState('Kore');
  const [toneInstruction, setToneInstruction] = useState('Say cheerfully and clearly:');
  const [isGenerating, setIsGenerating] = useState(false);
  const [audioUrl, setAudioUrl] = useState(null);
  const [isPlaying, setIsPlaying] = useState(false);
  const audioRef = useRef(null);

  const voices = [
    { name: 'Kore', gender: 'Female', description: 'Firm & Clear' },
    { name: 'Puck', gender: 'Male', description: 'Playful & Energetic' },
    { name: 'Zephyr', gender: 'Female', description: 'Smooth & Warm' },
    { name: 'Charon', gender: 'Male', description: 'Deep & Authoritative' },
    { name: 'Fenrir', gender: 'Male', description: 'Resonant & Engaging' },
    { name: 'Leda', gender: 'Female', description: 'Soft & Calm' }
  ];

  const handleGenerateVoice = async () => {
    if (!text.trim() || isGenerating) return;
    setIsGenerating(true);

    try {
      const fullPrompt = `${toneInstruction} ${text}`;
      const payload = {
        contents: [{ parts: [{ text: fullPrompt }] }],
        generationConfig: {
          responseModalities: ["AUDIO"],
          speechConfig: {
            voiceConfig: {
              prebuiltVoiceConfig: { voiceName: voice }
            }
          }
        },
        model: "gemini-2.5-flash-preview-tts"
      };

      const res = await fetchWithRetry(
        `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-tts:generateContent?key=${apiKey}`,
        {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify(payload)
        }
      );

      const audioB64 = res.candidates?.[0]?.content?.parts?.[0]?.inlineData?.data;
      if (!audioB64) throw new Error('No audio returned.');

      const wavBlobUrl = pcmToWav(audioB64, 24000);
      setAudioUrl(wavBlobUrl);
      showToast('Voice synthesized successfully!', 'success');
    } catch (err) {
      showToast(err.message || 'Voice synthesis failed', 'error');
    } finally {
      setIsGenerating(false);
    }
  };

  const togglePlayback = () => {
    if (!audioRef.current) return;
    if (isPlaying) {
      audioRef.current.pause();
      setIsPlaying(false);
    } else {
      audioRef.current.play();
      setIsPlaying(true);
    }
  };

  return (
    <div className="flex-1 flex flex-col md:flex-row gap-6 h-[calc(100vh-140px)] overflow-hidden">
      {/* Sidebar Voice Controls */}
      <div className="w-full md:w-80 bg-slate-900 border border-slate-800 rounded-2xl p-5 flex flex-col space-y-5 overflow-y-auto">
        <h2 className="font-semibold text-slate-200 text-sm flex items-center gap-2">
          <Volume2 className="w-4 h-4 text-indigo-400" /> Voice Settings
        </h2>

        {/* Voice Selection */}
        <div className="space-y-2">
          <label className="text-xs font-medium text-slate-300">Select Voice Actor</label>
          <div className="grid grid-cols-1 gap-2">
            {voices.map((v) => (
              <button
                key={v.name}
                onClick={() => setVoice(v.name)}
                className={`p-3 rounded-xl border text-left transition-all ${
                  voice === v.name
                    ? 'bg-indigo-600/20 text-indigo-300 border-indigo-500/50'
                    : 'bg-slate-800/40 text-slate-400 border-slate-700/40 hover:bg-slate-800'
                }`}
              >
                <div className="flex items-center justify-between">
                  <span className="font-semibold text-xs text-slate-200">{v.name}</span>
                  <span className="text-[10px] px-2 py-0.5 rounded-full bg-slate-800 text-slate-400">
                    {v.gender}
                  </span>
                </div>
                <p className="text-[11px] text-slate-400 mt-1">{v.description}</p>
              </button>
            ))}
          </div>
        </div>

        {/* Emotion / Tone Instruction */}
        <div className="space-y-2">
          <label className="text-xs font-medium text-slate-300">Expressive Tone Prompt</label>
          <input
            type="text"
            value={toneInstruction}
            onChange={(e) => setToneInstruction(e.target.value)}
            placeholder="e.g. Say in a dramatic whisper:"
            className="w-full bg-slate-800/80 text-white placeholder-slate-500 text-xs rounded-xl px-3 py-2 border border-slate-700/60 focus:outline-none focus:ring-2 focus:ring-indigo-500"
          />
        </div>
      </div>

      {/* Main Studio Area */}
      <div className="flex-1 bg-slate-900 border border-slate-800 rounded-2xl p-5 flex flex-col justify-between overflow-hidden">
        <div className="space-y-3">
          <label className="text-xs font-semibold uppercase tracking-wider text-slate-400">
            Script / Text Content
          </label>
          <textarea
            value={text}
            onChange={(e) => setText(e.target.value)}
            rows={8}
            className="w-full bg-slate-800/60 text-slate-100 placeholder-slate-500 text-sm rounded-xl p-4 border border-slate-700/60 focus:outline-none focus:ring-2 focus:ring-indigo-500 resize-none leading-relaxed"
          />
        </div>

        {/* Audio Player Card */}
        {audioUrl ? (
          <div className="my-4 p-4 bg-slate-800/80 rounded-2xl border border-slate-700 flex items-center justify-between">
            <audio
              ref={audioRef}
              src={audioUrl}
              onEnded={() => setIsPlaying(false)}
              className="hidden"
            />
            <div className="flex items-center space-x-3">
              <button
                onClick={togglePlayback}
                className="p-3 rounded-xl bg-indigo-600 hover:bg-indigo-500 text-white shadow-lg transition-transform active:scale-95"
              >
                {isPlaying ? <Square className="w-5 h-5 fill-current" /> : <Play className="w-5 h-5 fill-current ml-0.5" />}
              </button>
              <div>
                <p className="text-xs font-medium text-slate-200">Synthesized Speech ({voice})</p>
                <p className="text-[11px] text-slate-400">Ready to play or export</p>
              </div>
            </div>

            <a
              href={audioUrl}
              download="speech-omnimind.wav"
              className="p-2.5 rounded-xl bg-slate-700 hover:bg-slate-600 text-slate-200 transition-colors flex items-center space-x-2 text-xs"
            >
              <Download className="w-4 h-4" />
              <span>Save WAV</span>
            </a>
          </div>
        ) : (
          <div className="my-4 p-4 bg-slate-800/30 rounded-2xl border border-slate-800 text-center">
            <p className="text-xs text-slate-500">Audio preview player will appear here once generated.</p>
          </div>
        )}

        <button
          onClick={handleGenerateVoice}
          disabled={isGenerating || !text.trim()}
          className="w-full py-3 px-4 rounded-xl bg-indigo-600 hover:bg-indigo-500 disabled:opacity-50 text-white font-medium text-xs flex items-center justify-center space-x-2 shadow-lg transition-all"
        >
          {isGenerating ? (
            <>
              <RefreshCw className="w-4 h-4 animate-spin" />
              <span>Synthesizing Audio...</span>
            </>
          ) : (
            <>
              <Volume2 className="w-4 h-4" />
              <span>Generate Audio Speech</span>
            </>
          )}
        </button>
      </div>
    </div>
  );
}
