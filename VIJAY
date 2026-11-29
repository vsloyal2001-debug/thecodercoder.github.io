<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>VIJAY | ERP Implementation Engineer | Cloud ERP Solutions</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="">
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800;900&amp;display=swap" rel="stylesheet">
  <style>
    :root {
      --acn-purple: #A100FF;
      --acn-purple-bright: #B833FF;
      --acn-purple-dark: #7500C0;
      --acn-purple-deep: #3B0066;
      --acn-obsidian: #09090D;
      --acn-charcoal: #111118;
      --acn-surface: #171722;
      --acn-surface-light: #F5F4F9;
      --acn-ink: #0A0A0E;
    }

    * {
      box-sizing: border-box;
      scroll-behavior: smooth;
    }

    body {
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
      background-color: #FFFFFF;
      color: var(--acn-ink);
      overflow-x: hidden;
    }

    .acn-arrow {
      display: inline-block;
      width: 0.65em;
      height: 0.65em;
      border-top: 2.5px solid var(--acn-purple);
      border-right: 2.5px solid var(--acn-purple);
      transform: rotate(45deg);
      transition: transform 0.25s ease, border-color 0.25s ease;
    }

    .acn-card:hover .acn-arrow {
      transform: rotate(45deg) translate(3px, -3px);
      border-color: var(--acn-purple-dark);
    }

    .acn-grid-light {
      background-image:
        linear-gradient(to right, rgba(161, 0, 255, 0.06) 1px, transparent 1px),
        linear-gradient(to bottom, rgba(161, 0, 255, 0.06) 1px, transparent 1px);
      background-size: 44px 44px;
    }

    .acn-grid-dark {
      background-image:
        linear-gradient(to right, rgba(161, 0, 255, 0.14) 1px, transparent 1px),
        linear-gradient(to bottom, rgba(161, 0, 255, 0.14) 1px, transparent 1px);
      background-size: 44px 44px;
    }

    .reveal-section {
      opacity: 0;
      transform: translateY(24px);
      transition: opacity 0.6s cubic-bezier(0.22, 1, 0.36, 1), transform 0.6s cubic-bezier(0.22, 1, 0.36, 1);
    }

    .reveal-section.is-visible {
      opacity: 1;
      transform: translateY(0);
    }

    @keyframes auraPulse {
      0%, 100% {
        box-shadow: 0 0 0 0 rgba(161, 0, 255, 0.65), 0 0 24px rgba(161, 0, 255, 0.45);
        transform: scale(1);
      }
      50% {
        box-shadow: 0 0 0 10px rgba(161, 0, 255, 0), 0 0 36px rgba(184, 51, 255, 0.75);
        transform: scale(1.03);
      }
    }

    @keyframes waveBar {
      0%, 100% {
        transform: scaleY(0.25);
      }
      50% {
        transform: scaleY(1);
      }
    }

    .is-speaking-ring {
      animation: auraPulse 1.25s ease-in-out infinite;
    }

    .wave-bar {
      transform-origin: bottom;
      animation: waveBar 0.65s ease-in-out infinite;
    }
    .wave-bar:nth-child(2) { animation-delay: 0.1s; }
    .wave-bar:nth-child(3) { animation-delay: 0.2s; }
    .wave-bar:nth-child(4) { animation-delay: 0.3s; }
    .wave-bar:nth-child(5) { animation-delay: 0.4s; }
    .wave-bar:nth-child(6) { animation-delay: 0.5s; }

    .wave-idle .wave-bar {
      animation: none;
      transform: scaleY(0.25);
    }

    ::-webkit-scrollbar {
      width: 8px;
      height: 8px;
    }
    ::-webkit-scrollbar-track {
      background: #111118;
    }
    ::-webkit-scrollbar-thumb {
      background: #7500C0;
      border-radius: 9999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #A100FF;
    }
  </style>
</head>
<body class="bg-white text-[#0A0A0E] selection:bg-[#A100FF] selection:text-white">

  <!-- TOP ENTERPRISE HEADER & AUTOMATION TOOLBAR -->
  <header class="sticky top-0 z-50 bg-[#09090D]/95 backdrop-blur-md text-white border-b border-white/10">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex items-center justify-between h-16 gap-3">
        <a href="#top" class="flex items-center gap-3 shrink-0 group">
          <div class="w-9 h-9 rounded-lg bg-[#A100FF] flex items-center justify-center font-black text-white text-lg shadow-lg shadow-[#A100FF]/35 group-hover:bg-[#7500C0] transition">
            V
          </div>
          <div class="leading-tight">
            <div class="font-black tracking-tight text-sm sm:text-base flex items-center gap-1.5">
              <span>VIJAY</span>
              <span class="text-[#C77DFF] font-black">&gt;</span>
            </div>
            <div class="text-[10px] uppercase tracking-widest text-gray-400 hidden sm:block" data-i18n="headerSub">
              ERP Implementation Engineer | Cloud ERP Solutions
            </div>
          </div>
        </a>

        <nav class="hidden xl:flex items-center gap-5 text-xs font-semibold uppercase tracking-wider text-gray-300">
          <a href="#summary" class="hover:text-[#C77DFF] transition" data-i18n="navSummary">Summary</a>
          <a href="#achievements" class="hover:text-[#C77DFF] transition" data-i18n="navImpact">Achievements</a>
          <a href="#lifecycle" class="hover:text-[#C77DFF] transition" data-i18n="navLifecycle">Lifecycle</a>
          <a href="#experience" class="hover:text-[#C77DFF] transition" data-i18n="navExperience">Experience</a>
          <a href="#skills" class="hover:text-[#C77DFF] transition" data-i18n="navSkills">Skills</a>
          <a href="#credentials" class="hover:text-[#C77DFF] transition" data-i18n="navCredentials">Education</a>
          <a href="#contact" class="hover:text-[#C77DFF] transition" data-i18n="navContact">Contact</a>
        </nav>

        <div class="flex items-center gap-1.5 sm:gap-2">
          <label for="languageSelect" class="sr-only">Language</label>
          <select id="languageSelect" aria-label="Select Language" class="bg-[#171722] text-white text-xs font-semibold rounded-lg px-2.5 py-2 border border-white/15 focus:outline-none focus:border-[#A100FF] cursor-pointer">
            <option value="en">English (EN)</option>
            <option value="ta">தமிழ் (TA)</option>
            <option value="te">తెలుగు (TE)</option>
            <option value="hi">हिन्दी (HI)</option>
          </select>

          <button id="voiceListenBtn" type="button" title="Voice Command Recognition" class="inline-flex items-center gap-1.5 px-2.5 sm:px-3 py-2 rounded-lg text-xs font-semibold bg-[#171722] hover:bg-[#232334] border border-white/15 text-white transition cursor-pointer">
            <span id="micStatusDot" class="w-2 h-2 rounded-full bg-emerald-400"></span>
            <span class="hidden md:inline" data-i18n="voiceBtn">Voice Cmd</span>
          </button>

          <button id="narrationBtn" type="button" title="First-Person AI Narration" class="inline-flex items-center gap-1.5 px-2.5 sm:px-3 py-2 rounded-lg text-xs font-semibold bg-[#171722] hover:bg-[#232334] border border-[#A100FF]/45 text-[#E5B8FF] transition cursor-pointer">
            <span>🎙️</span>
            <span id="narrationBtnText" class="hidden md:inline" data-i18n="narrateBtn">Narrate</span>
          </button>

          <button id="musicBtn" type="button" title="Synthesized Background Music" class="inline-flex items-center gap-1.5 px-2.5 sm:px-3 py-2 rounded-lg text-xs font-semibold bg-[#171722] hover:bg-[#232334] border border-white/15 text-white transition cursor-pointer">
            <span id="musicIcon" class="text-[#C77DFF]">♪</span>
            <span class="hidden lg:inline" data-i18n="musicBtn">Music</span>
          </button>

          <button id="topViewCvBtn" type="button" class="hidden sm:inline-flex items-center gap-1 px-3 py-2 rounded-lg text-xs font-bold bg-white/10 hover:bg-white/20 text-white transition cursor-pointer" data-i18n="viewCv">
            View CV
          </button>

          <button id="topDownloadCvBtn" type="button" class="inline-flex items-center gap-1.5 px-3 sm:px-3.5 py-2 rounded-lg text-xs font-bold bg-[#A100FF] hover:bg-[#7500C0] text-white shadow-md shadow-[#A100FF]/30 transition cursor-pointer" data-i18n="downloadCv">
            Download CV
          </button>
        </div>
      </div>

      <div class="py-2 border-t border-white/10 flex flex-wrap items-center justify-between gap-2 text-xs">
        <div class="flex flex-wrap items-center gap-2">
          <button id="autoTourToggleBtn" type="button" class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full font-semibold bg-[#A100FF]/20 hover:bg-[#A100FF]/35 text-[#E5B8FF] border border-[#A100FF]/50 transition cursor-pointer">
            <span id="autoTourIcon">▶</span>
            <span id="autoTourText" data-i18n="startTour">Start Full Auto-Tour</span>
          </button>

          <button id="stopAllSpeechBtn" type="button" class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-full font-semibold bg-white/5 hover:bg-white/15 text-gray-200 border border-white/10 transition cursor-pointer">
            <span>⏹</span>
            <span data-i18n="stopBtn">Stop</span>
          </button>

          <label class="inline-flex items-center gap-1.5 text-gray-300 bg-[#151520] px-2.5 py-1 rounded-full border border-white/10">
            <span data-i18n="speedLabel">Speed:</span>
            <select id="paceSelect" class="bg-transparent text-white font-semibold focus:outline-none cursor-pointer">
              <option value="0.8" class="bg-[#151520]">0.8x</option>
              <option value="1" selected="" class="bg-[#151520]">1.0x</option>
              <option value="1.25" class="bg-[#151520]">1.25x</option>
              <option value="1.5" class="bg-[#151520]">1.5x</option>
            </select>
          </label>

          <div class="inline-flex items-center gap-1.5 text-gray-300 bg-[#151520] px-2.5 py-1 rounded-full border border-white/10">
            <span class="text-[11px] text-gray-400" data-i18n="volLabel">Music Vol</span>
            <input id="musicVolSlider" type="range" min="0" max="100" value="25" class="w-16 sm:w-20 accent-[#A100FF] cursor-pointer" aria-label="Background Music Volume">
          </div>
        </div>

        <div class="flex items-center gap-2.5">
          <button id="saveOfflineHtmlBtn" type="button" class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full font-semibold bg-white/10 hover:bg-white/20 text-purple-100 border border-white/15 transition cursor-pointer" data-i18n="saveOfflineBtn">
            Save Offline HTML
          </button>
          <span id="liveStatusText" class="text-[11px] text-[#D896FF] font-medium hidden md:inline">
            GitHub Pages Ready • Resume Grounded
          </span>
        </div>
      </div>
    </div>
  </header>

  <!-- VOICE COMMAND QUICK CHIPS BAR -->
  <div class="bg-[#150722] text-white border-b border-[#A100FF]/30">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-2 flex flex-wrap items-center justify-between gap-2">
      <span class="text-[11px] uppercase tracking-wider text-purple-200 font-semibold" data-i18n="cmdBarLabel">
        Voice Commands (Speak or Click):
      </span>
      <div class="flex items-center gap-1.5 overflow-x-auto pb-1 sm:pb-0">
        <button type="button" data-voice="start tour" class="voice-chip px-2.5 py-1 rounded-md text-[11px] bg-[#A100FF]/30 hover:bg-[#A100FF] text-white transition shrink-0 cursor-pointer">Start Tour</button>
        <button type="button" data-voice="go to experience" class="voice-chip px-2.5 py-1 rounded-md text-[11px] bg-white/10 hover:bg-[#A100FF] text-white transition shrink-0 cursor-pointer">Experience</button>
        <button type="button" data-voice="skills" class="voice-chip px-2.5 py-1 rounded-md text-[11px] bg-white/10 hover:bg-[#A100FF] text-white transition shrink-0 cursor-pointer">Skills</button>
        <button type="button" data-voice="education" class="voice-chip px-2.5 py-1 rounded-md text-[11px] bg-white/10 hover:bg-[#A100FF] text-white transition shrink-0 cursor-pointer">Education</button>
        <button type="button" data-voice="play music" class="voice-chip px-2.5 py-1 rounded-md text-[11px] bg-white/10 hover:bg-[#A100FF] text-white transition shrink-0 cursor-pointer">Play Music</button>
        <button type="button" data-voice="download cv" class="voice-chip px-2.5 py-1 rounded-md text-[11px] bg-white/10 hover:bg-[#A100FF] text-white transition shrink-0 cursor-pointer">Download CV</button>
        <button type="button" data-voice="translate to tamil" class="voice-chip px-2.5 py-1 rounded-md text-[11px] bg-white/10 hover:bg-[#A100FF] text-white transition shrink-0 cursor-pointer">தமிழ்</button>
        <button type="button" data-voice="translate to telugu" class="voice-chip px-2.5 py-1 rounded-md text-[11px] bg-white/10 hover:bg-[#A100FF] text-white transition shrink-0 cursor-pointer">తెలుగు</button>
        <button type="button" data-voice="translate to hindi" class="voice-chip px-2.5 py-1 rounded-md text-[11px] bg-white/10 hover:bg-[#A100FF] text-white transition shrink-0 cursor-pointer">हिन्दी</button>
        <button type="button" data-voice="translate to english" class="voice-chip px-2.5 py-1 rounded-md text-[11px] bg-white/10 hover:bg-[#A100FF] text-white transition shrink-0 cursor-pointer">English</button>
      </div>
    </div>
  </div>

  <!-- LIVE CAPTIONS & FIRST-PERSON SYNC BAR -->
  <div id="captionBar" class="bg-[#0F0818] text-white border-b border-[#A100FF]/40">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-2.5 flex flex-col sm:flex-row sm:items-center justify-between gap-2.5">
      <div class="flex items-start sm:items-center gap-3 min-w-0">
        <span id="captionStatusTag" class="shrink-0 px-2.5 py-0.5 rounded text-[10px] font-extrabold uppercase tracking-widest bg-[#A100FF]/25 text-[#E5B8FF] border border-[#A100FF]/40">
          LIVE CAPTIONS
        </span>
        <p id="captionText" class="text-xs sm:text-sm text-purple-100 font-medium leading-snug">
          Click "Narrate" or "Start Full Auto-Tour" to hear my first-person ("I" / "my") walkthrough based strictly on my resume.
        </p>
      </div>
      <div class="flex items-center gap-1.5 shrink-0">
        <button id="prevChapterBtn" type="button" class="px-2.5 py-1 rounded-md text-[11px] font-semibold bg-white/10 hover:bg-white/20 text-white transition cursor-pointer">
          ‹ Prev
        </button>
        <button id="nextChapterBtn" type="button" class="px-2.5 py-1 rounded-md text-[11px] font-semibold bg-[#A100FF]/30 hover:bg-[#A100FF] text-white transition cursor-pointer">
          Next ›
        </button>
      </div>
    </div>
  </div>

  <!-- FIXED / PINNED REAL-TIME SPEAKING PRESENTER WIDGET -->
  <aside id="fixedPresenterWidget" aria-label="Vijay Speaking Representation" class="fixed bottom-4 right-4 z-40 w-72 sm:w-80 rounded-2xl bg-[#111118]/95 text-white border border-[#A100FF]/50 shadow-2xl backdrop-blur-md p-3.5 transition-all">
    <div class="flex items-center justify-between gap-2 pb-2 border-b border-white/10">
      <div class="flex items-center gap-2 min-w-0">
        <span id="presenterLiveDot" class="w-2.5 h-2.5 rounded-full bg-gray-400 shrink-0"></span>
        <span class="text-[11px] font-extrabold uppercase tracking-wider text-[#D896FF] truncate" data-i18n="presenterBadge">
          Vijay • 1st-Person AI Presenter
        </span>
      </div>
      <button id="togglePresenterCompactBtn" type="button" title="Toggle Presenter Size" class="text-[11px] px-2 py-0.5 rounded bg-white/10 hover:bg-white/20 text-gray-200 cursor-pointer">
        —
      </button>
    </div>

    <div id="presenterBody" class="pt-2.5 flex items-center gap-3">
      <div id="presenterRing" class="relative w-20 h-20 rounded-full p-0.5 bg-gradient-to-tr from-[#7500C0] via-[#A100FF] to-[#E0AAFF] shrink-0">
        <div class="w-full h-full rounded-full overflow-hidden bg-[#1D1030] relative">
          <img id="presenterPhotoImg" src="Vijay Profile.png" alt="Vijay" onerror="this.style.display='none'; document.getElementById('presenterFallbackSvg').style.display='block';" class="w-full h-full object-cover object-top" style="display: block;">
          <svg id="presenterFallbackSvg" style="display: none;" viewBox="0 0 120 120" class="w-full h-full" role="img" aria-label="Vijay Portrait">
            <rect width="120" height="120" fill="#23123A"></rect>
            <circle cx="60" cy="46" r="21" fill="#D6A584"></circle>
            <path d="M36 40 C38 22, 82 22, 84 40 C78 30, 42 30, 36 40 Z" fill="#141118"></path>
            <path d="M44 52 Q60 60 76 52" fill="none" stroke="#3B2319" stroke-width="2.5" stroke-linecap="round"></path>
            <path d="M24 114 C28 84, 44 74, 60 74 C76 74, 92 84, 96 114 Z" fill="#1E294B"></path>
            <polygon points="55,75 65,75 62,102 60,108 58,102" fill="#A100FF"></polygon>
          </svg>
          <canvas id="speechOverlayCanvas" class="absolute inset-0 w-full h-full pointer-events-none" width="76" height="76"></canvas>
        </div>
      </div>

      <div class="min-w-0 flex-1">
        <div class="font-extrabold text-sm text-white truncate">Vijay</div>
        <div class="text-[11px] text-purple-200 truncate">ERP Implementation Engineer</div>
        <div id="presenterChapterLabel" class="text-[10px] text-[#C77DFF] font-semibold truncate mt-0.5">
          Ready for 1st-Person Narration
        </div>

        <div class="flex items-center gap-1 mt-1.5" role="group" aria-label="Profile Photo View Mode">
          <button id="viewPortraitBtn" type="button" class="px-2 py-0.5 rounded text-[10px] font-bold bg-[#A100FF] text-white transition cursor-pointer">
            Portrait
          </button>
          <button id="viewStandingBtn" type="button" class="px-2 py-0.5 rounded text-[10px] font-bold bg-white/10 hover:bg-white/20 text-gray-200 transition cursor-pointer">
            Standing / Suit
          </button>
        </div>

        <div id="presenterWave" class="wave-idle flex items-end gap-1 h-4 mt-2" aria-hidden="true">
          <span class="wave-bar w-1 h-full rounded-full bg-[#C77DFF]"></span>
          <span class="wave-bar w-1 h-full rounded-full bg-[#A100FF]"></span>
          <span class="wave-bar w-1 h-full rounded-full bg-[#E0AAFF]"></span>
          <span class="wave-bar w-1 h-full rounded-full bg-[#A100FF]"></span>
          <span class="wave-bar w-1 h-full rounded-full bg-[#C77DFF]"></span>
          <span class="wave-bar w-1 h-full rounded-full bg-[#E0AAFF]"></span>
        </div>

        <label class="mt-1.5 inline-flex items-center gap-1 text-[10px] text-gray-300 hover:text-white cursor-pointer underline">
          <span>Load local photo (Vijay Profile.png)</span>
          <input id="localPhotoInput" type="file" accept="image/*" class="sr-only">
        </label>
      </div>
    </div>
  </aside>

  <!-- MAIN CONTENT -->
  <main id="top">
    <section class="relative bg-[#0909
