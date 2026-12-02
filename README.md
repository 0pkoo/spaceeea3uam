<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Santuário nas Nuvens — Galeria Virtual 3D</title>

  <!-- Google Fonts: Alice (Títulos) e Barriecito (Texto Regular) -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link
    href="https://fonts.googleapis.com/css2?family=Alice&family=Barriecito&display=swap"
    rel="stylesheet"
  />

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- A-Frame WebXR Framework -->
  <script src="https://aframe.io/releases/1.5.0/aframe.min.js"></script>

  <!-- Tone.js para trilha sonora ambiente contemplativa -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/tone/14.8.49/Tone.js"></script>

  <style>
    html,
    body {
      margin: 0;
      padding: 0;
      width: 100%;
      height: 100%;
      overflow: hidden;
      background-color: #267ab3;
      font-family: "Barriecito", cursive, sans-serif;
      color: #fff6e8;
    }

    h1,
    h2,
    h3,
    h4,
    .font-heading {
      font-family: "Alice", Georgia, serif;
    }

    .font-body {
      font-family: "Barriecito", cursive, sans-serif;
    }

    .glass-panel {
      background: rgba(20, 44, 78, 0.72);
      backdrop-filter: blur(12px);
      -webkit-backdrop-filter: blur(12px);
      border: 1px solid rgba(255, 246, 232, 0.25);
      box-shadow: 0 12px 36px rgba(10, 24, 48, 0.45);
    }

    .nav-pill {
      background: rgba(38, 122, 179, 0.48);
      border: 1px solid rgba(255, 246, 232, 0.3);
      transition: all 0.2s ease;
    }

    .nav-pill:hover,
    .nav-pill:active {
      background: rgba(169, 147, 255, 0.55);
      border-color: #fff6e8;
      transform: translateY(-1px);
    }
  </style>
</head>
<body>
  <!-- Cabeçalho e Barra de Teleporte Superior -->
  <header
    class="fixed top-3 left-3 right-3 z-30 flex flex-wrap items-center justify-between gap-2 pointer-events-none"
  >
    <div class="glass-panel rounded-2xl px-4 py-2.5 pointer-events-auto">
      <h1 class="font-heading text-lg sm:text-xl tracking-wide text-[#fff6e8] leading-tight">
        Santuário nas Nuvens
      </h1>
      <p class="font-body text-xs sm:text-sm text-[#d9eaff] opacity-90">
        Galeria Contemplativa • Clique em uma capela para contemplar
      </p>
    </div>

    <nav
      aria-label="Navegação entre capelas"
      class="glass-panel rounded-2xl p-1.5 flex flex-wrap items-center gap-1.5 pointer-events-auto"
    >
      <button
        onclick="teleportToCenter()"
        class="nav-pill rounded-xl px-2.5 py-1.5 text-xs sm:text-sm text-[#fff6e8] cursor-pointer"
      >
        Centro
      </button>
      <button
        onclick="teleportToChapel(0)"
        class="nav-pill rounded-xl px-2.5 py-1.5 text-xs sm:text-sm text-[#fff6e8] cursor-pointer"
      >
        1ª Capela
      </button>
      <button
        onclick="teleportToChapel(1)"
        class="nav-pill rounded-xl px-2.5 py-1.5 text-xs sm:text-sm text-[#fff6e8] cursor-pointer"
      >
        2ª Capela
      </button>
      <button
        onclick="teleportToChapel(2)"
        class="nav-pill rounded-xl px-2.5 py-1.5 text-xs sm:text-sm text-[#fff6e8] cursor-pointer"
      >
        3ª Capela
      </button>
      <button
        onclick="teleportToChapel(3)"
        class="nav-pill rounded-xl px-2.5 py-1.5 text-xs sm:text-sm text-[#fff6e8] cursor-pointer"
      >
        4ª Capela
      </button>
      <button
        id="ambient-audio-btn"
        type="button"
        onclick="toggleAmbientMusic()"
        class="nav-pill rounded-xl px-3 py-1.5 text-xs sm:text-sm text-[#fff6e8] cursor-pointer flex items-center gap-1.5 border-[#A993FF]/60"
        title="Ativar ou silenciar música de fundo"
      >
        <span id="ambient-audio-icon">🔇</span>
        <span id="ambient-audio-label">Música</span>
      </button>
    </nav>
  </header>

  <!-- Indicador Flutuante ao Passar o Cursor sobre uma Capela -->
  <div
    id="hover-prompt"
    class="hidden fixed bottom-16 left-1/2 -translate-x-1/2 z-30 glass-panel rounded-2xl px-5 py-2.5 text-center pointer-events-none"
  >
    <p id="hover-title" class="font-heading text-base sm:text-lg text-[#fff6e8]">
      1ª Capela — PURIFICAÇÃO
    </p>
    <p class="font-body text-xs sm:text-sm text-[#A993FF]">
      Clique para abrir a obra em destaque
    </p>
  </div>

  <!-- Rodapé com Controles de Movimento -->
  <footer
    class="fixed bottom-3 left-1/2 -translate-x-1/2 z-20 glass-panel rounded-2xl px-4 py-1.5 text-center pointer-events-none w-max max-w-[94vw]"
  >
    <p class="font-body text-xs sm:text-sm text-[#e6f2ff]">
      Arraste para olhar ao redor • Use WASD / Setas para caminhar • Clique em uma capela ou ative a música ambiente
    </p>
  </footer>

  <!-- Modal Overlay da Capela -->
  <div
    id="chapel-overlay-modal"
    class="hidden fixed inset-0 z-40 items-center justify-center p-3 sm:p-6 bg-[#071122]/80 backdrop-blur-md"
    onclick="if (event.target === this) closeChapelOverlay()"
  >
    <div
      class="glass-panel rounded-3xl w-full max-w-3xl max-h-[90vh] overflow-y-auto p-5 sm:p-7 text-[#fff6e8] relative"
    >
      <div class="flex items-start justify-between gap-4 border-b border-[#fff6e8]/20 pb-3.5">
        <div>
          <span
            id="modal-chapel-badge"
            class="inline-block rounded-full bg-[#A993FF]/25 border border-[#A993FF]/50 px-3 py-0.5 text-xs sm:text-sm text-[#e6dcff] mb-1.5"
          >
            1ª Capela • Acervo do Santuário
          </span>
          <h2 id="modal-art-title" class="font-heading text-2xl sm:text-3xl text-[#fff6e8]">
            PURIFICAÇÃO
          </h2>
        </div>
        <button
          type="button"
          onclick="closeChapelOverlay()"
          class="nav-pill rounded-xl px-3.5 py-2 text-xs sm:text-sm text-[#fff6e8] cursor-pointer shrink-0"
        >
          ✕ Fechar
        </button>
      </div>

      <!-- Área de Prévia da Obra em Proporção Original (Imagem Única ou Galeria Horizontal) -->
      <div
        class="my-5 rounded-2xl bg-[#0c192e]/75 border border-[#fff6e8]/20 p-3 sm:p-4 flex flex-col items-center justify-center"
      >
        <!-- Modo Imagem Única (Capelas 1, 2 e 3) -->
        <div id="modal-single-image-container" class="w-full flex flex-col items-center justify-center">
          <img
            id="modal-art-image"
            src=""
            alt="Obra exposta na capela"
            class="max-h-80 w-auto max-w-full object-contain rounded-xl shadow-lg cursor-zoom-in"
            onclick="openFullscreenImage(this.src)"
          />
          <div class="mt-3 flex flex-wrap items-center justify-center gap-2.5">
            <button
              onclick="openFullscreenImage(document.getElementById('modal-art-image').src)"
              class="nav-pill rounded-xl px-3.5 py-1.5 text-xs sm:text-sm text-[#fff6e8] cursor-pointer"
            >
              🔍 Ver Imagem Completa
            </button>
          </div>
        </div>

        <!-- Modo Galeria Horizontal Rolável (Capela 4) -->
        <div id="modal-horizontal-gallery-container" class="hidden w-full">
          <div class="flex items-center justify-between gap-2 mb-2.5 px-1">
            <span id="gallery-counter-badge" class="font-body text-xs sm:text-sm text-[#c5dfff]">
              Arraste ou role para o lado • 6 obras na série
            </span>
            <div class="flex items-center gap-1.5">
              <button
                type="button"
                onclick="scrollHorizontalGallery(-1)"
                class="nav-pill rounded-lg px-2.5 py-1 text-xs sm:text-sm text-[#fff6e8] cursor-pointer"
                aria-label="Rolar galeria para a esquerda"
              >
                ◀ Anterior
              </button>
              <button
                type="button"
                onclick="scrollHorizontalGallery(1)"
                class="nav-pill rounded-lg px-2.5 py-1 text-xs sm:text-sm text-[#fff6e8] cursor-pointer"
                aria-label="Rolar galeria para a direita"
              >
                Próxima ▶
              </button>
            </div>
          </div>

          <div
            id="modal-horizontal-track"
            class="flex flex-row gap-4 overflow-x-auto pb-3 pt-1 px-1 snap-x snap-mandatory scroll-smooth"
            style="scrollbar-width: thin; scrollbar-color: rgba(169, 147, 255, 0.7) rgba(12, 25, 46, 0.4);"
          ></div>
        </div>
      </div>

      <!-- Técnica e Descrição Curatorial -->
      <div class="space-y-3">
        <div class="rounded-2xl bg-[#267ab3]/25 border border-[#fff6e8]/15 px-4 py-2.5">
          <p class="font-heading text-xs uppercase tracking-wider text-[#c5dfff]">Técnica</p>
          <p id="modal-art-technique" class="font-body text-sm sm:text-base text-[#fff6e8]">
            Ilustração manual e edição de imagem
          </p>
        </div>

        <div class="rounded-2xl bg-[#162b4d]/55 border border-[#fff6e8]/15 px-4 py-3.5">
          <p class="font-heading text-xs uppercase tracking-wider text-[#c5dfff] mb-1">
            Sobre a Obra
          </p>
          <p
            id="modal-art-description"
            class="font-body text-base sm:text-lg leading-relaxed whitespace-pre-line text-[#fff6e8]"
          ></p>
        </div>
      </div>
    </div>
  </div>

  <!-- Visualizador em Tela Cheia da Obra -->
  <div
    id="fullscreen-image-modal"
    class="hidden fixed inset-0 z-50 items-center justify-center p-4 bg-black/90 backdrop-blur-lg"
    onclick="closeFullscreenImage()"
  >
    <button
      onclick="closeFullscreenImage()"
      class="fixed top-4 right-4 nav-pill rounded-xl px-4 py-2 text-sm text-[#fff6e8] cursor-pointer z-50"
    >
      ✕ Sair da Tela Cheia
    </button>
    <img
      id="fullscreen-art-img"
      src=""
      alt="Obra ampliada em tela cheia"
      class="max-h-[92vh] max-w-[94vw] w-auto h-auto object-contain rounded-2xl shadow-2xl"
    />
  </div>

  <!-- Cena Virtual 3D A-Frame -->
  <a-scene
    fog="type: exponential; color: #2b7bc0; density: 0.014"
    renderer="antialias: true; colorManagement: true"
    cursor="rayOrigin: mouse"
    raycaster="objects: .clickable"
    vr-mode-ui="enabled: true"
  >
    <a-assets timeout="10000"></a-assets>

    <!-- Céu Estilizado de Nuvens -->
    <a-sky id="cloud-sky-dome" radius="95" color="#267ab3"></a-sky>

    <!-- Iluminação Melancólica (#267ab3) e Acolhedora (#A993FF) -->
    <a-light type="ambient" color="#A993FF" intensity="0.72"></a-light>
    <a-light
      type="hemisphere"
      color="#A993FF"
      groundColor="#267ab3"
      intensity="0.65"
    ></a-light>
    <a-light
      type="directional"
      color="#fff6e8"
      intensity="0.75"
      position="12 24 14"
    ></a-light>
    <a-light
      type="point"
      color="#A993FF"
      intensity="0.85"
      distance="32"
      position="0 7.5 0"
    ></a-light>

    <!-- Piso Principal do Salão com Textura Granulada -->
    <a-cylinder
      id="main-stone-floor"
      radius="21.5"
      height="0.4"
      position="0 -0.2 0"
      color="#33548c"
    ></a-cylinder>

    <!-- Plataforma Central Elevada (Dais) -->
    <a-cylinder
      id="inner-sanctum-dais"
      radius="5.6"
      height="0.16"
      position="0 0.08 0"
      color="#3d619e"
    ></a-cylinder>

    <!-- Anel de Luz Vermelha na Borda da Base Principal -->
    <a-torus
      id="base-red-rim"
      radius="21.45"
      radius-tubular="0.16"
      rotation="90 0 0"
      position="0 0.14 0"
      material="color: #ff2438; emissive: #ff1e32; emissiveIntensity: 1.75; roughness: 0.2"
    ></a-torus>

    <!-- Container das Pequenas Chamas e Pontos de Luz Vermelha na Borda da Base -->
    <a-entity id="base-edge-flames"></a-entity>

    <!-- Camadas de Névoa / Nuvem ao Nível do Solo -->
    <a-plane
      id="ground-mist-upper"
      width="56"
      height="56"
      rotation="-90 0 0"
      position="0 0.24 0"
      animation="property: rotation; to: -90 360 0; dur: 180000; easing: linear; loop: true"
    ></a-plane>

    <a-plane
      id="ground-mist-lower"
      width="64"
      height="64"
      rotation="-90 0 0"
      position="0 0.12 0"
      animation="property: rotation; to: -90 -360 0; dur: 240000; easing: linear; loop: true"
    ></a-plane>

    <!-- Nuvens Baixas ao Redor da Borda do Piso -->
    <a-entity id="ground-mist-clusters"></a-entity>

    <!-- Anéis de Nuvens Circulantes ao Redor da Galeria -->
    <a-entity
      id="circulating-clouds-inner"
      animation="property: rotation; to: 0 360 0; dur: 135000; easing: linear; loop: true"
    ></a-entity>

    <a-entity
      id="circulating-clouds-outer"
      animation="property: rotation; to: 0 -360 0; dur: 210000; easing: linear; loop: true"
    ></a-entity>

    <!-- Container das 4 Capelas em Retábulo Arqueado -->
    <a-entity id="chapels-container"></a-entity>

    <!-- Câmera e Controles do Visitante -->
    <a-entity id="camera-rig" position="0 0 0" rotation="0 0 0">
      <a-camera
        id="main-camera"
        position="0 1.75 0"
        look-controls="pointerLockEnabled: false"
        wasd-controls="acceleration: 28"
      ></a-camera>
    </a-entity>
  </a-scene>

  <script>
    // =========================================================================
    // 0. TRILHA SONORA AMBIENTE: CANTO GREGORIANO & SOLACE (TONE.JS)
    // =========================================================================
    let isMusicPlaying = false;
    let ambientInitialized = false;
    let droneSynth = null;
    let choirSynth = null;
    let solaceBellSynth = null;
    let droneLoop = null;
    let chantLoop = null;

    async function setupAmbientMusic() {
      if (ambientInitialized || typeof Tone === "undefined") return;
      ambientInitialized = true;

      // Reverberação ampla de catedral / santuário nas nuvens
      const cathedralReverb = new Tone.Reverb({
        decay: 11.0,
        wet: 0.72
      }).toDestination();
      await cathedralReverb.generate();

      // Filtro de formante vocal suave para simular ressonância coral
      const vocalFormant = new Tone.Filter({
        frequency: 780,
        type: "bandpass",
        Q: 1.4
      }).connect(cathedralReverb);

      const warmLowPass = new Tone.Filter({
        frequency: 1150,
        type: "lowpass",
        rolloff: -12
      }).connect(cathedralReverb);

      // Bordão (Drone) grave de quinta justa em Dó/Ré Dórico para sustentação contemplativa
      droneSynth = new Tone.PolySynth(Tone.Synth, {
        oscillator: { type: "fatsine", count: 3, spread: 18 },
        envelope: {
          attack: 3.5,
          decay: 2.0,
          sustain: 0.75,
          release: 5.5
        },
        volume: -17
      }).connect(warmLowPass);

      // Vozes de canto gregoriano (monofonia/organum paralelo suave com vibrato lento)
      choirSynth = new Tone.PolySynth(Tone.AMSynth, {
        harmonicity: 1.5,
        oscillator: { type: "triangle" },
        modulation: { type: "sine" },
        envelope: {
          attack: 1.4,
          decay: 1.2,
          sustain: 0.68,
          release: 3.4
        },
        modulationEnvelope: {
          attack: 1.8,
          decay: 0.8,
          sustain: 0.5,
          release: 2.5
        },
        volume: -15
      }).connect(vocalFormant);

      // Toques sutis de consolo ("Solace") como raios de luz atravessando as nuvens
      solaceBellSynth = new Tone.PolySynth(Tone.Synth, {
        oscillator: { type: "sine" },
        envelope: {
          attack: 0.8,
          decay: 2.6,
          sustain: 0.08,
          release: 4.5
        },
        volume: -23
      }).connect(cathedralReverb);

      // Bordões modais graves (Ré Dórico)
      const drones = [
        ["D2", "A2", "D3"],
        ["C2", "G2", "C3"],
        ["Bb1", "F2", "Bb2"],
        ["A1", "E2", "A2"]
      ];
      let droneStep = 0;

      droneLoop = new Tone.Loop((time) => {
        const chord = drones[droneStep % drones.length];
        droneSynth.triggerAttackRelease(chord, "2m", time);
        droneStep++;
      }, "2m");

      // Frases melódicas inspiradas no canto gregoriano (modo Dórico em Ré) em organum de quinta
      const gregorianPhrases = [
        { notes: ["D3", "A3"], dur: "2n" },
        { notes: ["F3", "C4"], dur: "4n" },
        { notes: ["G3", "D4"], dur: "2n" },
        { notes: ["A3", "E4"], dur: "1n" },
        { notes: ["G3", "D4"], dur: "4n" },
        { notes: ["F3", "C4"], dur: "4n" },
        { notes: ["E3", "B3"], dur: "2n" },
        { notes: ["D3", "A3"], dur: "1n" },
        { notes: ["A3", "E4"], dur: "2n" },
        { notes: ["C4", "G4"], dur: "4n" },
        { notes: ["B3", "F#4"], dur: "4n" },
        { notes: ["A3", "E4"], dur: "2n" },
        { notes: ["G3", "D4"], dur: "4n" },
        { notes: ["F3", "C4"], dur: "4n" },
        { notes: ["E3", "B3"], dur: "2n" },
        { notes: ["D3", "A3"], dur: "1m" }
      ];

      const solaceNotes = ["A4", "F4", "E4", "D5", "C5", "A4", "G4", "F4"];
      let phraseStep = 0;

      chantLoop = new Tone.Loop((time) => {
        const phrase = gregorianPhrases[phraseStep % gregorianPhrases.length];
        choirSynth.triggerAttackRelease(phrase.notes, phrase.dur, time);

        if (phraseStep % 2 === 0) {
          const solaceNote = solaceNotes[(phraseStep / 2) % solaceNotes.length];
          solaceBellSynth.triggerAttackRelease(solaceNote, "1n", time + 0.35);
        }
        phraseStep++;
      }, "2n");

      Tone.Transport.bpm.value = 38;
    }

    function updateMusicButtonUI(playing) {
      const iconEl = document.getElementById("ambient-audio-icon");
      const labelEl = document.getElementById("ambient-audio-label");
      const btnEl = document.getElementById("ambient-audio-btn");
      if (iconEl) iconEl.textContent = playing ? "🔊" : "🔇";
      if (labelEl) labelEl.textContent = playing ? "Canto Ativo" : "Música";
      if (btnEl) {
        btnEl.style.background = playing
          ? "rgba(169, 147, 255, 0.52)"
          : "rgba(38, 122, 179, 0.48)";
      }
    }

    async function toggleAmbientMusic(forceStart = false) {
      if (typeof Tone === "undefined") return;
      try {
        await Tone.start();
        if (!ambientInitialized) {
          await setupAmbientMusic();
        }

        if (forceStart && isMusicPlaying) return;

        if (!isMusicPlaying) {
          if (droneLoop && droneLoop.state !== "started") droneLoop.start(0);
          if (chantLoop && chantLoop.state !== "started") chantLoop.start("4n");
          Tone.Transport.start();
          isMusicPlaying = true;
        } else {
          Tone.Transport.pause();
          if (droneSynth) droneSynth.releaseAll();
          if (choirSynth) choirSynth.releaseAll();
          if (solaceBellSynth) solaceBellSynth.releaseAll();
          isMusicPlaying = false;
        }
        updateMusicButtonUI(isMusicPlaying);
      } catch (err) {
        console.warn("Não foi possível iniciar o áudio:", err);
      }
    }

    // Inicia suavemente na primeira interação do visitante com a cena 3D (respeitando políticas dos navegadores)
    function unlockAudioOnFirstInteraction() {
      const handler = () => {
        if (!isMusicPlaying) {
          toggleAmbientMusic(true);
        }
        window.removeEventListener("pointerdown", handler);
        window.removeEventListener("keydown", handler);
      };
      window.addEventListener("pointerdown", handler, { once: true });
      window.addEventListener("keydown", handler, { once: true });
    }

    // =========================================================================
    // 1. DADOS DAS 4 OBRAS E CAPELAS DO SANTUÁRIO
    // =========================================================================
    let galleryInitialized = false;
    const resolvedArtworkSources = {};

    function driveUrls(fileId) {
      return [
        `https://lh3.googleusercontent.com/d/${fileId}`,
        `https://drive.google.com/thumbnail?id=${fileId}&sz=w2000`,
        `https://drive.google.com/uc?export=view&id=${fileId}`
      ];
    }

    const ARTWORKS = [
      {
        id: 0,
        chapelLabel: "1ª Capela",
        title: "PURIFICAÇÃO",
        technique: "Ilustração manual e edição de imagem por programas digitais",
        description:
          "A obra PURIFICAÇÃO representa uma luta interna entre a tentação, a consciência e a vontade de mudar tendo o contraste entre o vermelho e o azul traz essa sensação de conflito, mostrando dois lados que parecem estar em constante disputa.\nA ideia é representar que a purificação não acontece simplesmente evitando os próprios conflitos, mas enfrentando aquilo que existe dentro de nós. Obra composta por Ilustração manual e edição de imagem por programas digitais.",
        imageUrls: driveUrls("1BDWehlEvFYhXgpUoJ07t8ot1ZrdZM-Fd")
      },
      {
        id: 1,
        chapelLabel: "2ª Capela",
        title: "SANCTUS",
        technique: "Colagem digital, textura de frotagem e edição no Photoshop",
        description:
          "A Obra Sanctus representa quando percebemos o que há uma luz em meio ao caos de nosso dia a dia. A Frase em latim \"AEQUUM EST ID, QUOD MAGNI PRETT EST, MAGNO PRETIO CONSTARE.\" significa que \"É justo que aquilo que tem grande valor custe um grande preço\". O quis muito sobre o que escolhemos como ideal e de como escolher o bem sobrenatural, muita das fezes é visto como desnecessário.",
        imageUrls: driveUrls("1HxUBQ08L_mjZdiEHldSflsgA-rXB1k6b")
      },
      {
        id: 2,
        chapelLabel: "3ª Capela",
        title: "PUREZA DA ALMA",
        technique: "Ilustração digital e composição fotográfica",
        description:
          "A liberdade de um espírito que permanece leve diante das turbulências da vida entre o céu, as águas e o voo de um pássaro, a figura representa a serenidade de quem encontra beleza na própria essência. Uma celebração da pureza que não está na perfeição, mas na capacidade de florescer, renovar-se e permanecer livre.",
        imageUrls: driveUrls("18eH9l2rxNAAiQLQeNSiZubVTdM05_AtR")
      },
      {
        id: 3,
        chapelLabel: "4ª Capela",
        title: "AFETO",
        technique: "Série visual • Composição digital e tipografia",
        description:
          "Uma composição que traduz o afeto como expressão de espiritualidade, acolhimento e conexão humana. A tipografia em destaque, combinada à figura simbólica da pomba, evoca a presença do amor, da paz e da fé. O contraste entre o azul profundo e o amarelo suave cria uma atmosfera contemplativa, onde o sentimento se transforma em imagem.",
        imageUrls: driveUrls("1UH0ve-BANPNub9CEklZqskqO7SU9_91_"),
        gallerySeries: [
          {
            label: "Obra Principal — Afeto",
            urls: driveUrls("1UH0ve-BANPNub9CEklZqskqO7SU9_91_")
          },
          {
            label: "Série Afeto • Estudo I",
            urls: driveUrls("1qcsDbQdwgfCn6juru5F2CaG8eUeZDHWt")
          },
          {
            label: "Série Afeto • Estudo II",
            urls: driveUrls("1RQjHnMEpsSeT1QKUzZfB8LmAV-VUH5Gx")
          },
          {
            label: "Série Afeto • Estudo III",
            urls: driveUrls("15zTJL5Ja1_Gp3FT-zt5YxIzjmVmH7nyh")
          },
          {
            label: "Série Afeto • Estudo IV",
            urls: driveUrls("16IUDnpCqZZqzQih7nULumsBv6RRKoHtd")
          },
          {
            label: "Série Afeto • Estudo V",
            urls: driveUrls("14zbM2IweUMgvq8nG9RelmuTkxH9exSl7")
          }
        ]
      }
    ];

    // =========================================================================
    // 2. NAVEGAÇÃO, TELEPORTE E MODAL OVERLAY DAS CAPELAS
    // =========================================================================
    function teleportToCenter() {
      const rig = document.getElementById("camera-rig");
      const cam = document.getElementById("main-camera");
      if (rig) {
        rig.setAttribute("position", "0 0 0");
        rig.setAttribute("rotation", "0 0 0");
      }
      if (cam) {
        cam.setAttribute("position", "0 1.75 0");
      }
    }

    function teleportToChapel(index) {
      const total = ARTWORKS.length;
      const angle = (index / total) * Math.PI * 2;
      const chapelRadius = 14.5;
      const standDistance = 8.4;

      const x = Math.sin(angle) * (chapelRadius - standDistance);
      const z = -Math.cos(angle) * (chapelRadius - standDistance);
      const rotY = (-angle * 180) / Math.PI;

      const rig = document.getElementById("camera-rig");
      const cam = document.getElementById("main-camera");
      if (rig) {
        rig.setAttribute("position", `${x.toFixed(3)} 0 ${z.toFixed(3)}`);
        rig.setAttribute("rotation", `0 ${rotY.toFixed(2)} 0`);
      }
      if (cam) {
        cam.setAttribute("position", "0 1.75 0");
      }
    }

    function applyFallbackChainToImg(imgEl, urlList, fallbackTitle) {
      let idx = 0;
      function next() {
        if (idx >= urlList.length) {
          const fallbackCanvas = generateArtworkPainting({ title: fallbackTitle });
          imgEl.src = fallbackCanvas.toDataURL("image/png");
          return;
        }
        imgEl.src = urlList[idx++];
      }
      imgEl.onerror = next;
      next();
    }

    function scrollHorizontalGallery(direction) {
      const track = document.getElementById("modal-horizontal-track");
      if (!track) return;
      const step = Math.max(260, track.clientWidth * 0.72);
      track.scrollBy({ left: direction * step, behavior: "smooth" });
    }

    function openChapelOverlay(artId) {
      const art = ARTWORKS.find((item) => item.id === artId);
      if (!art) return;

      const modal = document.getElementById("chapel-overlay-modal");
      const badgeEl = document.getElementById("modal-chapel-badge");
      const titleEl = document.getElementById("modal-art-title");
      const techEl = document.getElementById("modal-art-technique");
      const descEl = document.getElementById("modal-art-description");
      const singleBox = document.getElementById("modal-single-image-container");
      const singleImg = document.getElementById("modal-art-image");
      const galleryBox = document.getElementById("modal-horizontal-gallery-container");
      const galleryTrack = document.getElementById("modal-horizontal-track");
      const counterBadge = document.getElementById("gallery-counter-badge");

      badgeEl.textContent = `${art.chapelLabel} • Acervo do Santuário`;
      titleEl.textContent = art.title;
      techEl.textContent = art.technique;
      descEl.textContent = art.description;

      if (art.gallerySeries && art.gallerySeries.length > 0) {
        singleBox.classList.add("hidden");
        galleryBox.classList.remove("hidden");
        galleryTrack.innerHTML = "";
        galleryTrack.scrollLeft = 0;

        if (counterBadge) {
          counterBadge.textContent = `Arraste ou role para o lado • ${art.gallerySeries.length} obras na série`;
        }

        art.gallerySeries.forEach((entry, idx) => {
          const card = document.createElement("div");
          card.className =
            "snap-center shrink-0 w-[82%] sm:w-[70%] rounded-2xl bg-[#081224]/90 border border-[#fff6e8]/20 p-3 flex flex-col items-center justify-between gap-2.5";

          const imgWrap = document.createElement("div");
          imgWrap.className =
            "w-full h-64 sm:h-72 flex items-center justify-center overflow-hidden rounded-xl bg-[#050c18]";

          const img = document.createElement("img");
          img.alt = entry.label;
          img.className =
            "max-h-full max-w-full w-auto h-auto object-contain rounded-lg cursor-zoom-in";
          applyFallbackChainToImg(img, entry.urls, `${art.title} (${idx + 1})`);
          img.onclick = () => openFullscreenImage(img.src);
          imgWrap.appendChild(img);

          const footerRow = document.createElement("div");
          footerRow.className = "w-full flex items-center justify-between gap-2 pt-1";

          const caption = document.createElement("span");
          caption.className = "font-body text-xs sm:text-sm text-[#e6f2ff]";
          caption.textContent = `${idx + 1}/${art.gallerySeries.length} — ${entry.label}`;

          const zoomBtn = document.createElement("button");
          zoomBtn.type = "button";
          zoomBtn.className =
            "nav-pill rounded-lg px-2.5 py-1 text-xs text-[#fff6e8] cursor-pointer shrink-0";
          zoomBtn.textContent = "🔍 Ampliar";
          zoomBtn.onclick = () => openFullscreenImage(img.src);

          footerRow.appendChild(caption);
          footerRow.appendChild(zoomBtn);

          card.appendChild(imgWrap);
          card.appendChild(footerRow);
          galleryTrack.appendChild(card);
        });
      } else {
        galleryBox.classList.add("hidden");
        singleBox.classList.remove("hidden");
        const urls = resolvedArtworkSources[art.id]
          ? [resolvedArtworkSources[art.id], ...(art.imageUrls || [])]
          : art.imageUrls || [];
        applyFallbackChainToImg(singleImg, urls, art.title);
      }

      modal.classList.remove("hidden");
      modal.classList.add("flex");
    }

    function closeChapelOverlay() {
      const modal = document.getElementById("chapel-overlay-modal");
      if (modal) {
        modal.classList.add("hidden");
        modal.classList.remove("flex");
      }
    }

    function openFullscreenImage(src) {
      if (!src) return;
      const fsModal = document.getElementById("fullscreen-image-modal");
      const fsImg = document.getElementById("fullscreen-art-img");
      if (fsModal && fsImg) {
        fsImg.src = src;
        fsModal.classList.remove("hidden");
        fsModal.classList.add("flex");
      }
    }

    function closeFullscreenImage() {
      const fsModal = document.getElementById("fullscreen-image-modal");
      if (fsModal) {
        fsModal.classList.add("hidden");
        fsModal.classList.remove("flex");
      }
    }

    // =========================================================================
    // 3. GERADORES DE TEXTURAS PROCEDURAIS (CÉU, NUVENS, PISO E CAPAS HALFTONE)
    // =========================================================================
    function registerCanvasTexture(assetsEl, id, canvas) {
      let existing = document.getElementById(id);
      if (existing) {
        existing.remove();
      }
      canvas.id = id;
      assetsEl.appendChild(canvas);
      return id;
    }

    function generateCloudscapeSkyTexture() {
      const canvas = document.createElement("canvas");
      canvas.width = 1024;
      canvas.height = 512;
      const ctx = canvas.getContext("2d");

      const skyGrad = ctx.createLinearGradient(0, 0, 0, canvas.height);
      skyGrad.addColorStop(0, "#1c63a6");
      skyGrad.addColorStop(0.55, "#267ab3");
      skyGrad.addColorStop(0.85, "#4d96d4");
      skyGrad.addColorStop(1, "#82b8ea");
      ctx.fillStyle = skyGrad;
      ctx.fillRect(0, 0, canvas.width, canvas.height);

      for (let i = 0; i < 18000; i++) {
        const x = Math.random() * canvas.width;
        const y = Math.random() * canvas.height;
        ctx.fillStyle =
          i % 3 === 0 ? "rgba(255, 250, 236, 0.10)" : "rgba(18, 66, 122, 0.12)";
        ctx.fillRect(x, y, 1.8, 1.8);
      }

      function drawStippledCloud(cx, cy, rx, ry) {
        const g = ctx.createRadialGradient(cx, cy - ry * 0.25, ry * 0.15, cx, cy, rx);
        g.addColorStop(0, "rgba(255, 252, 240, 0.94)");
        g.addColorStop(0.55, "rgba(210, 234, 255, 0.65)");
        g.addColorStop(1, "rgba(38, 122, 179, 0)");
        ctx.fillStyle = g;
        ctx.beginPath();
        ctx.ellipse(cx, cy, rx, ry, 0, 0, Math.PI * 2);
        ctx.fill();
      }

      const cloudPositions = [
        [140, 110, 120, 48],
        [210, 125, 95, 40],
        [480, 95, 145, 52],
        [560, 115, 100, 42],
        [820, 130, 135, 50],
        [890, 145, 90, 38],
        [95, 240, 130, 45],
        [360, 220, 155, 55],
        [680, 245, 140, 48],
        [940, 230, 115, 44],
        [240, 330, 165, 52],
        [590, 345, 150, 48],
        [860, 335, 140, 46]
      ];
      cloudPositions.forEach(([x, y, rx, ry]) => drawStippledCloud(x, y, rx, ry));

      return canvas;
    }

    function drawBlurredArtworkBackdrop(ctx, art, width, height) {
      // Cria um canvas intermediário para pintar a composição inspirada na obra e aplicar desfoque real
      const baseCanvas = document.createElement("canvas");
      baseCanvas.width = width;
      baseCanvas.height = height;
      const bctx = baseCanvas.getContext("2d");

      if (art.id === 0) {
        // PURIFICAÇÃO: conflito dramático entre vermelho incandescente e azul profundo
        const bg = bctx.createLinearGradient(0, 0, width, height);
        bg.addColorStop(0, "#140408");
        bg.addColorStop(0.5, "#080b18");
        bg.addColorStop(1, "#051026");
        bctx.fillStyle = bg;
        bctx.fillRect(0, 0, width, height);

        const redFlame = bctx.createRadialGradient(
          width * 0.24,
          height * 0.56,
          20,
          width * 0.24,
          height * 0.56,
          width * 0.62
        );
        redFlame.addColorStop(0, "rgba(255, 34, 42, 0.92)");
        redFlame.addColorStop(0.5, "rgba(185, 14, 24, 0.58)");
        redFlame.addColorStop(1, "rgba(120, 0, 10, 0)");
        bctx.fillStyle = redFlame;
        bctx.fillRect(0, 0, width, height);

        const blueSoul = bctx.createRadialGradient(
          width * 0.74,
          height * 0.44,
          20,
          width * 0.74,
          height * 0.44,
          width * 0.65
        );
        blueSoul.addColorStop(0, "rgba(38, 122, 255, 0.90)");
        blueSoul.addColorStop(0.52, "rgba(20, 62, 185, 0.56)");
        blueSoul.addColorStop(1, "rgba(8, 22, 95, 0)");
        bctx.fillStyle = blueSoul;
        bctx.fillRect(0, 0, width, height);

        const violetClash = bctx.createRadialGradient(
          width * 0.5,
          height * 0.5,
          10,
          width * 0.5,
          height * 0.5,
          width * 0.42
        );
        violetClash.addColorStop(0, "rgba(169, 105, 255, 0.45)");
        violetClash.addColorStop(1, "rgba(169, 105, 255, 0)");
        bctx.fillStyle = violetClash;
        bctx.fillRect(0, 0, width, height);
      } else if (art.id === 1) {
        // SANCTUS: luz dourada e marfim rompendo o caos sombrio texturizado
        const bg = bctx.createLinearGradient(0, 0, width, height);
        bg.addColorStop(0, "#1c1824");
        bg.addColorStop(0.5, "#2b2436");
        bg.addColorStop(1, "#141829");
        bctx.fillStyle = bg;
        bctx.fillRect(0, 0, width, height);

        const sacredLight = bctx.createRadialGradient(
          width * 0.5,
          height * 0.45,
          16,
          width * 0.5,
          height * 0.45,
          width * 0.62
        );
        sacredLight.addColorStop(0, "rgba(255, 246, 220, 0.95)");
        sacredLight.addColorStop(0.35, "rgba(242, 206, 132, 0.68)");
        sacredLight.addColorStop(0.7, "rgba(169, 147, 255, 0.32)");
        sacredLight.addColorStop(1, "rgba(28, 24, 36, 0)");
        bctx.fillStyle = sacredLight;
        bctx.fillRect(0, 0, width, height);

        // Textura orgânica de frotagem no fundo
        for (let i = 0; i < 4500; i++) {
          const rx = Math.random() * width;
          const ry = Math.random() * height;
          bctx.fillStyle =
            i % 2 === 0 ? "rgba(255, 244, 214, 0.14)" : "rgba(15, 12, 22, 0.22)";
          bctx.fillRect(rx, ry, 5, 2.5);
        }
      } else if (art.id === 2) {
        // PUREZA DA ALMA: céu crepuscular azul-celeste, nuvens douradas, silhueta verde/azul e luz prismática
        const sky = bctx.createLinearGradient(0, 0, 0, height);
        sky.addColorStop(0, "#27588c");
        sky.addColorStop(0.42, "#4b7da8");
        sky.addColorStop(0.66, "#d9b58f");
        sky.addColorStop(0.76, "#24364a");
        sky.addColorStop(1, "#0d131c");
        bctx.fillStyle = sky;
        bctx.fillRect(0, 0, width, height);

        // Nuvens iluminadas ao entardecer
        const cloudGlow = bctx.createRadialGradient(
          width * 0.45,
          height * 0.56,
          20,
          width * 0.45,
          height * 0.56,
          width * 0.58
        );
        cloudGlow.addColorStop(0, "rgba(255, 238, 204, 0.72)");
        cloudGlow.addColorStop(0.55, "rgba(145, 216, 235, 0.35)");
        cloudGlow.addColorStop(1, "rgba(39, 88, 140, 0)");
        bctx.fillStyle = cloudGlow;
        bctx.fillRect(0, 0, width, height);

        // Reflexos luminosos laterais e central em azul/verde-água
        const figureAura = bctx.createRadialGradient(
          width * 0.5,
          height * 0.44,
          15,
          width * 0.5,
          height * 0.44,
          width * 0.38
        );
        figureAura.addColorStop(0, "rgba(92, 184, 230, 0.78)");
        figureAura.addColorStop(0.55, "rgba(116, 189, 134, 0.45)");
        figureAura.addColorStop(1, "rgba(39, 88, 140, 0)");
        bctx.fillStyle = figureAura;
        bctx.fillRect(0, 0, width, height);

        // Reflexos quentes nas bordas inferiores
        [0.12, 0.88].forEach((sideX) => {
          const sideGlow = bctx.createRadialGradient(
            width * sideX,
            height * 0.68,
            10,
            width * sideX,
            height * 0.68,
            width * 0.28
          );
          sideGlow.addColorStop(0, "rgba(255, 214, 150, 0.75)");
          sideGlow.addColorStop(0.6, "rgba(232, 128, 142, 0.38)");
          sideGlow.addColorStop(1, "rgba(0, 0, 0, 0)");
          bctx.fillStyle = sideGlow;
          bctx.fillRect(0, 0, width, height);
        });
      } else {
        // AFETO: azul profundo contemplativo, nuances crepusculares e brilho amarelo suave
        const bg = bctx.createLinearGradient(0, 0, width, height);
        bg.addColorStop(0, "#1c436b");
        bg.addColorStop(0.48, "#29467a");
        bg.addColorStop(1, "#16385c");
        bctx.fillStyle = bg;
        bctx.fillRect(0, 0, width, height);

        const sunsetAmber = bctx.createRadialGradient(
          width * 0.62,
          height * 0.34,
          15,
          width * 0.62,
          height * 0.34,
          width * 0.48
        );
        sunsetAmber.addColorStop(0, "rgba(224, 122, 95, 0.58)");
        sunsetAmber.addColorStop(0.6, "rgba(86, 102, 168, 0.32)");
        sunsetAmber.addColorStop(1, "rgba(28, 67, 107, 0)");
        bctx.fillStyle = sunsetAmber;
        bctx.fillRect(0, 0, width, height);

        const warmYellow = bctx.createRadialGradient(
          width * 0.5,
          height * 0.62,
          20,
          width * 0.5,
          height * 0.62,
          width * 0.56
        );
        warmYellow.addColorStop(0, "rgba(252, 213, 142, 0.75)");
        warmYellow.addColorStop(0.5, "rgba(245, 194, 118, 0.34)");
        warmYellow.addColorStop(1, "rgba(22, 56, 92, 0)");
        bctx.fillStyle = warmYellow;
        bctx.fillRect(0, 0, width, height);
      }

      // Aplica o desfoque suave sobre o fundo da capa e expande levemente para evitar bordas transparentes
      ctx.save();
      ctx.filter = "blur(22px)";
      ctx.drawImage(baseCanvas, -28, -28, width + 56, height + 56);
      ctx.restore();

      // Véu atmosférico sutil para garantir contraste uniforme e alta legibilidade do título
      const legibilityVignette = ctx.createRadialGradient(
        width * 0.5,
        height * 0.52,
        width * 0.1,
        width * 0.5,
        height * 0.52,
        height * 0.62
      );
      legibilityVignette.addColorStop(0, "rgba(10, 20, 42, 0.28)");
      legibilityVignette.addColorStop(0.65, "rgba(10, 20, 42, 0.42)");
      legibilityVignette.addColorStop(1, "rgba(6, 14, 30, 0.62)");
      ctx.fillStyle = legibilityVignette;
      ctx.fillRect(0, 0, width, height);

      // Granulação artística sutil sobre o fundo desfocado
      for (let i = 0; i < 8500; i++) {
        const gx = Math.random() * width;
        const gy = Math.random() * height;
        ctx.fillStyle =
          i % 2 === 0 ? "rgba(255, 248, 236, 0.06)" : "rgba(8, 16, 36, 0.08)";
        ctx.fillRect(gx, gy, 1.5, 1.5);
      }
    }

    function generateArtworkPainting(art) {
      const canvas = document.createElement("canvas");
      canvas.width = 640;
      canvas.height = 1024;
      const ctx = canvas.getContext("2d");

      // 1. Pinta o fundo inspirado na obra com desfoque aplicado
      drawBlurredArtworkBackdrop(ctx, art, canvas.width, canvas.height);

      // 2. Tipografia centralizada no meio da capa com máxima legibilidade
      const words = art.title.trim().split(/\s+/);
      const lines = [];
      if (words.length <= 1) {
        lines.push(words[0] || art.title);
      } else if (words.length === 2) {
        lines.push(words[0], words[1]);
      } else {
        const mid = Math.ceil(words.length / 2);
        lines.push(words.slice(0, mid).join(" "), words.slice(mid).join(" "));
      }

      ctx.save();
      ctx.textAlign = "center";
      ctx.textBaseline = "middle";

      const maxTextWidth = canvas.width - 96;
      let fontSize = lines.length > 1 ? 74 : 80;
      ctx.font = `bold ${fontSize}px "Alice", Georgia, serif`;

      while (
        fontSize > 38 &&
        lines.some((line) => ctx.measureText(line).width > maxTextWidth)
      ) {
        fontSize -= 3;
        ctx.font = `bold ${fontSize}px "Alice", Georgia, serif`;
      }

      const lineHeight = fontSize * 1.12;
      // Centro óptico do nicho completo (retângulo + luneta arqueada)
      const centerX = canvas.width * 0.5;
      const centerY = canvas.height * 0.53;
      const startY = centerY - ((lines.length - 1) * lineHeight) / 2;

      // Halo suave atrás do texto para destacar contra qualquer variação de luz
      const textHalo = ctx.createRadialGradient(
        centerX,
        centerY,
        16,
        centerX,
        centerY,
        canvas.width * 0.44
      );
      textHalo.addColorStop(0, "rgba(8, 16, 36, 0.48)");
      textHalo.addColorStop(1, "rgba(8, 16, 36, 0)");
      ctx.fillStyle = textHalo;
      ctx.fillRect(0, centerY - 220, canvas.width, 440);

      // Filetes ornamentais finos acima e abaixo do nome da obra
      const ruleHalfWidth = 110;
      const topRuleY = startY - fontSize * 0.78;
      const bottomRuleY = startY + (lines.length - 1) * lineHeight + fontSize * 0.74;

      ctx.strokeStyle = "rgba(255, 246, 232, 0.55)";
      ctx.lineWidth = 2;
      ctx.beginPath();
      ctx.moveTo(centerX - ruleHalfWidth, topRuleY);
      ctx.lineTo(centerX + ruleHalfWidth, topRuleY);
      ctx.moveTo(centerX - ruleHalfWidth, bottomRuleY);
      ctx.lineTo(centerX + ruleHalfWidth, bottomRuleY);
      ctx.stroke();

      // Desenha cada linha do nome da obra com sombra suave e preenchimento marfim luminoso
      lines.forEach((line, idx) => {
        const ly = startY + idx * lineHeight;
        ctx.shadowColor = "rgba(5, 11, 26, 0.85)";
        ctx.shadowBlur = 18;
        ctx.shadowOffsetX = 0;
        ctx.shadowOffsetY = 4;

        ctx.fillStyle = "#fff6e8";
        ctx.fillText(line, centerX, ly);
      });

      ctx.restore();

      return canvas;
    }

    function generate3DCloudSurfaceTexture() {
      const canvas = document.createElement("canvas");
      canvas.width = 512;
      canvas.height = 512;
      const ctx = canvas.getContext("2d");

      const grad = ctx.createLinearGradient(0, 0, 0, 512);
      grad.addColorStop(0, "#fffdf5");
      grad.addColorStop(0.45, "#d8eeff");
      grad.addColorStop(0.78, "#5aa4dc");
      grad.addColorStop(1, "#267ab3");
      ctx.fillStyle = grad;
      ctx.fillRect(0, 0, 512, 512);

      for (let i = 0; i < 9500; i++) {
        const x = Math.random() * 512;
        const y = Math.random() * 512;
        ctx.fillStyle = i % 2 === 0 ? "rgba(255,252,240,0.12)" : "rgba(30,96,150,0.11)";
        ctx.fillRect(x, y, 2, 2);
      }
      return canvas;
    }

    function generateFloorTexture() {
      const canvas = document.createElement("canvas");
      canvas.width = 512;
      canvas.height = 512;
      const ctx = canvas.getContext("2d");

      ctx.fillStyle = "#33548c";
      ctx.fillRect(0, 0, 512, 512);

      for (let i = 0; i < 24000; i++) {
        const x = Math.random() * 512;
        const y = Math.random() * 512;
        const pick = i % 3;
        ctx.fillStyle =
          pick === 0
            ? "rgba(255, 246, 232, 0.09)"
            : pick === 1
            ? "rgba(169, 147, 255, 0.11)"
            : "rgba(22, 36, 68, 0.16)";
        ctx.fillRect(x, y, 1.6, 1.6);
      }

      ctx.strokeStyle = "rgba(255, 246, 232, 0.18)";
      ctx.lineWidth = 2;
      [96, 176, 244].forEach((rad) => {
        ctx.beginPath();
        ctx.arc(256, 256, rad, 0, Math.PI * 2);
        ctx.stroke();
      });

      return canvas;
    }

    function generateMistTexture() {
      const canvas = document.createElement("canvas");
      canvas.width = 512;
      canvas.height = 512;
      const ctx = canvas.getContext("2d");
      ctx.clearRect(0, 0, 512, 512);

      const radial = ctx.createRadialGradient(256, 256, 95, 256, 256, 252);
      radial.addColorStop(0, "rgba(180, 215, 250, 0)");
      radial.addColorStop(0.55, "rgba(195, 224, 255, 0.25)");
      radial.addColorStop(0.82, "rgba(235, 245, 255, 0.62)");
      radial.addColorStop(1, "rgba(255, 251, 240, 0.85)");
      ctx.fillStyle = radial;
      ctx.fillRect(0, 0, 512, 512);
      return canvas;
    }

    function generateCarvedWoodTexture() {
      const canvas = document.createElement("canvas");
      canvas.width = 512;
      canvas.height = 512;
      const ctx = canvas.getContext("2d");

      ctx.fillStyle = "#fff6e8";
      ctx.fillRect(0, 0, 512, 512);

      for (let i = 0; i < 6500; i++) {
        const x = Math.random() * 512;
        const y = Math.random() * 512;
        ctx.fillStyle = i % 2 === 0 ? "rgba(235, 220, 198, 0.28)" : "rgba(255, 255, 255, 0.35)";
        ctx.fillRect(x, y, 2, 1.5);
      }

      ctx.strokeStyle = "rgba(218, 200, 176, 0.38)";
      ctx.lineWidth = 3;
      for (let y = 16; y < 512; y += 32) {
        ctx.beginPath();
        ctx.moveTo(0, y);
        ctx.lineTo(512, y);
        ctx.stroke();
      }
      return canvas;
    }

    // =========================================================================
    // 4. CONSTRUTOR DA CAPELA EM RETÁBULO ARQUEADO (#fff6e8)
    // =========================================================================
    function buildRetableChapel(art, index, total, ivoryTexId) {
      const radius = 14.5;
      const angle = (index / total) * Math.PI * 2;
      const x = Math.sin(angle) * radius;
      const z = -Math.cos(angle) * radius;
      const rotY = (-angle * 180) / Math.PI;

      const root = document.createElement("a-entity");
      root.setAttribute("id", `chapel-root-${art.id}`);
      root.setAttribute("position", `${x.toFixed(3)} 0 ${z.toFixed(3)}`);
      root.setAttribute("rotation", `0 ${rotY.toFixed(2)} 0`);

      const ivoryMat = `src: #${ivoryTexId}; color: #fff6e8; roughness: 0.42; metalness: 0.08`;

      // Base do pedestal no piso
      const plinth = document.createElement("a-box");
      plinth.setAttribute("width", "3.2");
      plinth.setAttribute("height", "0.35");
      plinth.setAttribute("depth", "1.1");
      plinth.setAttribute("position", "0 0.175 0");
      plinth.setAttribute("material", ivoryMat);
      root.appendChild(plinth);

      // Mísula inferior afunilada em estilo barroco
      const corbelUpper = document.createElement("a-box");
      corbelUpper.setAttribute("width", "2.75");
      corbelUpper.setAttribute("height", "0.42");
      corbelUpper.setAttribute("depth", "0.68");
      corbelUpper.setAttribute("position", "0 1.48 0.06");
      corbelUpper.setAttribute("material", ivoryMat);
      root.appendChild(corbelUpper);

      const corbelMid = document.createElement("a-box");
      corbelMid.setAttribute("width", "1.95");
      corbelMid.setAttribute("height", "0.45");
      corbelMid.setAttribute("depth", "0.58");
      corbelMid.setAttribute("position", "0 1.06 0.04");
      corbelMid.setAttribute("material", ivoryMat);
      root.appendChild(corbelMid);

      const corbelTip = document.createElement("a-cone");
      corbelTip.setAttribute("radius-bottom", "0.65");
      corbelTip.setAttribute("radius-top", "0.05");
      corbelTip.setAttribute("height", "0.62");
      corbelTip.setAttribute("rotation", "180 0 0");
      corbelTip.setAttribute("position", "0 0.56 0.02");
      corbelTip.setAttribute("material", ivoryMat);
      root.appendChild(corbelTip);

      // Cornija saliente frisada
      const ledge = document.createElement("a-box");
      ledge.setAttribute("width", "3.45");
      ledge.setAttribute("height", "0.24");
      ledge.setAttribute("depth", "0.92");
      ledge.setAttribute("position", "0 1.80 0.12");
      ledge.setAttribute("material", ivoryMat);
      root.appendChild(ledge);

      // Painel traseiro do nicho
      const backPanel = document.createElement("a-box");
      backPanel.setAttribute("width", "2.55");
      backPanel.setAttribute("height", "3.35");
      backPanel.setAttribute("depth", "0.18");
      backPanel.setAttribute("position", "0 3.55 -0.06");
      backPanel.setAttribute("material", "color: #161d36; roughness: 0.85");
      root.appendChild(backPanel);

      const backArch = document.createElement("a-cylinder");
      backArch.setAttribute("radius", "1.275");
      backArch.setAttribute("height", "0.18");
      backArch.setAttribute("rotation", "90 0 0");
      backArch.setAttribute("position", "0 5.22 -0.06");
      backArch.setAttribute("material", "color: #161d36; roughness: 0.85");
      root.appendChild(backArch);

      // Pilastras laterais esquerda e direita com bases e capitéis escalonados
      [-1.32, 1.32].forEach((px) => {
        const pilasterBase = document.createElement("a-box");
        pilasterBase.setAttribute("width", "0.46");
        pilasterBase.setAttribute("height", "0.28");
        pilasterBase.setAttribute("depth", "0.44");
        pilasterBase.setAttribute("position", `${px} 2.06 0.14`);
        pilasterBase.setAttribute("material", ivoryMat);
        root.appendChild(pilasterBase);

        const pilasterShaft = document.createElement("a-box");
        pilasterShaft.setAttribute("width", "0.36");
        pilasterShaft.setAttribute("height", "2.85");
        pilasterShaft.setAttribute("depth", "0.34");
        pilasterShaft.setAttribute("position", `${px} 3.62 0.12`);
        pilasterShaft.setAttribute("material", ivoryMat);
        root.appendChild(pilasterShaft);

        const pilasterCap = document.createElement("a-box");
        pilasterCap.setAttribute("width", "0.52");
        pilasterCap.setAttribute("height", "0.26");
        pilasterCap.setAttribute("depth", "0.48");
        pilasterCap.setAttribute("position", `${px} 5.16 0.15`);
        pilasterCap.setAttribute("material", ivoryMat);
        root.appendChild(pilasterCap);
      });

      // Moldura de arco concêntrica superior
      const outerArch = document.createElement("a-torus");
      outerArch.setAttribute("radius", "1.32");
      outerArch.setAttribute("radius-tubular", "0.14");
      outerArch.setAttribute("arc", "180");
      outerArch.setAttribute("position", "0 5.28 0.12");
      outerArch.setAttribute("material", ivoryMat);
      root.appendChild(outerArch);

      const innerArch = document.createElement("a-torus");
      innerArch.setAttribute("radius", "1.12");
      innerArch.setAttribute("radius-tubular", "0.08");
      innerArch.setAttribute("arc", "180");
      innerArch.setAttribute("position", "0 5.28 0.15");
      innerArch.setAttribute("material", ivoryMat);
      root.appendChild(innerArch);

      // Medalhão oval barroco no ápice do arco
      const medallionOuter = document.createElement("a-cylinder");
      medallionOuter.setAttribute("radius", "0.38");
      medallionOuter.setAttribute("height", "0.18");
      medallionOuter.setAttribute("rotation", "90 0 0");
      medallionOuter.setAttribute("scale", "0.85 1 1.18");
      medallionOuter.setAttribute("position", "0 6.66 0.20");
      medallionOuter.setAttribute("material", ivoryMat);
      root.appendChild(medallionOuter);

      const medallionGem = document.createElement("a-sphere");
      medallionGem.setAttribute("radius", "0.14");
      medallionGem.setAttribute("position", "0 6.66 0.28");
      medallionGem.setAttribute("material", "color: #A993FF; emissive: #A993FF; emissiveIntensity: 0.65");
      root.appendChild(medallionGem);

      // Tela da obra de arte ocupando todo o espaço interno da capa da capela
      const coverMat = `src: #tex-art-${art.id}; shader: flat; side: double; transparent: false`;

      const artPlane = document.createElement("a-plane");
      artPlane.setAttribute("id", `chapel-art-plane-${art.id}`);
      artPlane.setAttribute("width", "2.44");
      artPlane.setAttribute("height", "3.42");
      artPlane.setAttribute("position", "0 3.63 0.05");
      artPlane.setAttribute("material", coverMat);
      root.appendChild(artPlane);

      // Preenchimento completo da luneta arqueada superior da capa da capela
      const artArchCap = document.createElement("a-circle");
      artArchCap.setAttribute("radius", "1.22");
      artArchCap.setAttribute("theta-start", "0");
      artArchCap.setAttribute("theta-length", "180");
      artArchCap.setAttribute("segments", "48");
      artArchCap.setAttribute("position", "0 5.33 0.05");
      artArchCap.setAttribute("material", coverMat);
      root.appendChild(artArchCap);

      // Luz pontual suave de destaque na obra
      const chapelLight = document.createElement("a-light");
      chapelLight.setAttribute("type", "point");
      chapelLight.setAttribute("color", "#A993FF");
      chapelLight.setAttribute("intensity", "0.55");
      chapelLight.setAttribute("distance", "7.5");
      chapelLight.setAttribute("position", "0 4.4 1.35");
      root.appendChild(chapelLight);

      // Área interativa invisível cobrindo toda a capela
      const hitBox = document.createElement("a-box");
      hitBox.setAttribute("width", "3.4");
      hitBox.setAttribute("height", "6.8");
      hitBox.setAttribute("depth", "1.1");
      hitBox.setAttribute("position", "0 3.5 0.25");
      hitBox.setAttribute("material", "opacity: 0; transparent: true; depthWrite: false");
      hitBox.classList.add("clickable");

      hitBox.addEventListener("mouseenter", () => {
        chapelLight.setAttribute("intensity", "1.05");
        const prompt = document.getElementById("hover-prompt");
        const hoverTitle = document.getElementById("hover-title");
        if (prompt && hoverTitle) {
          hoverTitle.textContent = `${art.chapelLabel} — ${art.title}`;
          prompt.classList.remove("hidden");
        }
      });

      hitBox.addEventListener("mouseleave", () => {
        chapelLight.setAttribute("intensity", "0.55");
        const prompt = document.getElementById("hover-prompt");
        if (prompt) {
          prompt.classList.add("hidden");
        }
      });

      hitBox.addEventListener("click", () => {
        openChapelOverlay(art.id);
      });

      root.appendChild(hitBox);
      return root;
    }

    // =========================================================================
    // 5. INICIALIZAÇÃO DA GALERIA E ANÉIS DE NUVENS CIRCULANTES
    // =========================================================================
    function initGallery() {
      if (galleryInitialized) return;
      const assets = document.querySelector("a-assets");
      const chapelsContainer = document.getElementById("chapels-container");
      const innerClouds = document.getElementById("circulating-clouds-inner");
      const outerClouds = document.getElementById("circulating-clouds-outer");

      if (!assets || !chapelsContainer) return;
      galleryInitialized = true;

      // 1. Texturas procedurais principais
      const skyTexId = registerCanvasTexture(assets, "tex-sky-dome", generateCloudscapeSkyTexture());
      const cloud3dTexId = registerCanvasTexture(assets, "tex-cloud-3d", generate3DCloudSurfaceTexture());
      const floorTexId = registerCanvasTexture(assets, "tex-floor-grain", generateFloorTexture());
      const mistTexId = registerCanvasTexture(assets, "tex-mist-layer", generateMistTexture());
      const ivoryTexId = registerCanvasTexture(assets, "tex-ivory-carved", generateCarvedWoodTexture());

      const skyEl = document.getElementById("cloud-sky-dome");
      if (skyEl) {
        skyEl.setAttribute("material", `src: #${skyTexId}; shader: flat; side: back`);
      }

      const mainFloor = document.getElementById("main-stone-floor");
      if (mainFloor) {
        mainFloor.setAttribute(
          "material",
          `src: #${floorTexId}; repeat: 2 2; roughness: 0.65; metalness: 0.05`
        );
      }

      const daisFloor = document.getElementById("inner-sanctum-dais");
      if (daisFloor) {
        daisFloor.setAttribute(
          "material",
          `src: #${floorTexId}; repeat: 1 1; roughness: 0.6; metalness: 0.08`
        );
      }

      const mistUpper = document.getElementById("ground-mist-upper");
      if (mistUpper) {
        mistUpper.setAttribute(
          "material",
          `src: #${mistTexId}; transparent: true; opacity: 0.85; depthWrite: false; shader: flat`
        );
      }

      const mistLower = document.getElementById("ground-mist-lower");
      if (mistLower) {
        mistLower.setAttribute(
          "material",
          `src: #${mistTexId}; transparent: true; opacity: 0.72; depthWrite: false; shader: flat`
        );
      }

      // 2. Registrar texturas de capa halftone das 4 capelas e construir os retábulos
      ARTWORKS.forEach((art, index) => {
        const coverCanvas = generateArtworkPainting(art);
        const texId = `tex-art-${art.id}`;
        registerCanvasTexture(assets, texId, coverCanvas);

        const chapelEl = buildRetableChapel(art, index, ARTWORKS.length, ivoryTexId);
        chapelsContainer.appendChild(chapelEl);
      });

      // 3. Construir anéis de nuvens 3D circulantes ao redor da galeria
      function spawnCloudCluster(parent, radius, y, angleRad, scaleMult) {
        const cluster = document.createElement("a-entity");
        const cx = Math.sin(angleRad) * radius;
        const cz = -Math.cos(angleRad) * radius;
        cluster.setAttribute("position", `${cx.toFixed(2)} ${y.toFixed(2)} ${cz.toFixed(2)}`);
        cluster.setAttribute("rotation", `0 ${((-angleRad * 180) / Math.PI).toFixed(1)} 0`);

        const puffs = [
          { x: 0, y: 0.4, z: 0, sx: 4.8, sy: 1.5, sz: 2.6 },
          { x: -2.4, y: 0.1, z: 0.3, sx: 3.3, sy: 1.15, sz: 2.1 },
          { x: 2.5, y: 0.05, z: -0.2, sx: 3.5, sy: 1.2, sz: 2.2 },
          { x: -0.9, y: 1.05, z: 0.15, sx: 2.6, sy: 1.1, sz: 1.8 },
          { x: 1.1, y: 0.9, z: -0.1, sx: 2.4, sy: 1.0, sz: 1.7 }
        ];

        puffs.forEach((p) => {
          const puff = document.createElement("a-sphere");
          puff.setAttribute("position", `${p.x * scaleMult} ${p.y * scaleMult} ${p.z * scaleMult}`);
          puff.setAttribute("scale", `${p.sx * scaleMult} ${p.sy * scaleMult} ${p.sz * scaleMult}`);
          puff.setAttribute("segments-width", "18");
          puff.setAttribute("segments-height", "12");
          puff.setAttribute(
            "material",
            `src: #${cloud3dTexId}; roughness: 0.92; metalness: 0.02; color: #f6fbff`
          );
          cluster.appendChild(puff);
        });

        parent.appendChild(cluster);
      }

      if (innerClouds) {
        const innerCount = 12;
        for (let i = 0; i < innerCount; i++) {
          const angle = (i / innerCount) * Math.PI * 2;
          const yOffset = 5.5 + Math.sin(i * 1.7) * 2.4;
          const scale = 0.85 + (i % 3) * 0.22;
          spawnCloudCluster(innerClouds, 25.5, yOffset, angle, scale);
        }
      }

      if (outerClouds) {
        const outerCount = 16;
        for (let i = 0; i < outerCount; i++) {
          const angle = (i / outerCount) * Math.PI * 2 + 0.2;
          const yOffset = 10.5 + Math.cos(i * 1.3) * 3.8;
          const scale = 1.25 + (i % 4) * 0.28;
          spawnCloudCluster(outerClouds, 42.0, yOffset, angle, scale);
        }
      }

      // 4. Nuvens baixas ao redor da borda externa do piso (sem cobrir as chamas)
      const mistClusters = document.getElementById("ground-mist-clusters");
      if (mistClusters) {
        const lowCount = 14;
        for (let i = 0; i < lowCount; i++) {
          const angle = (i / lowCount) * Math.PI * 2;
          spawnCloudCluster(mistClusters, 24.4, 0.25, angle, 0.85);
        }
      }

      // 5. Luz vermelha e chamas animadas densas e dispersas cobrindo toda a borda da base principal
      const edgeFlamesContainer = document.getElementById("base-edge-flames");
      if (edgeFlamesContainer) {
        const flameCount = 72;
        const rimRadius = 21.32;

        for (let i = 0; i < flameCount; i++) {
          // Distribuição contínua e dispersa cobrindo todos os espaços vazios ao longo da borda
          const baseAngle = (i / flameCount) * Math.PI * 2;
          const jitterAngle = Math.sin(i * 4.7) * 0.022;
          const angle = baseAngle + jitterAngle;
          const radialOffset = rimRadius + Math.cos(i * 3.1) * 0.24;
          const fx = Math.sin(angle) * radialOffset;
          const fz = -Math.cos(angle) * radialOffset;

          const flameGroup = document.createElement("a-entity");
          flameGroup.setAttribute("position", `${fx.toFixed(3)} 0.14 ${fz.toFixed(3)}`);
          flameGroup.setAttribute(
            "rotation",
            `${(Math.sin(i * 2.1) * 4).toFixed(1)} ${((-angle * 180) / Math.PI).toFixed(1)} ${(Math.cos(i * 1.9) * 5).toFixed(1)}`
          );

          // Braseiro / base incandescente nos pontos principais
          if (i % 2 === 0) {
            const brazier = document.createElement("a-cylinder");
            brazier.setAttribute("radius", "0.34");
            brazier.setAttribute("height", "0.18");
            brazier.setAttribute("position", "0 0.09 0");
            brazier.setAttribute("material", "color: #1c0b12; roughness: 0.65");
            flameGroup.appendChild(brazier);
          }

          // Variação orgânica entre chamas altas e chamas médias intermediárias
          const isMajor = i % 3 === 0;
          const baseHeight = isMajor ? 1.68 : 1.18 + (i % 2) * 0.24;
          const baseRadius = isMajor ? 0.38 : 0.28;
          const hScale = 1.05 + (i % 4) * 0.18;
          const dur = 480 + (i % 6) * 95;

          // Língua de fogo externa (vermelho intenso)
          const outerFlame = document.createElement("a-cone");
          outerFlame.setAttribute("radius-bottom", baseRadius.toFixed(2));
          outerFlame.setAttribute("radius-top", "0.02");
          outerFlame.setAttribute("height", baseHeight.toFixed(2));
          outerFlame.setAttribute("position", `0 ${(baseHeight * 0.54).toFixed(2)} 0`);
          outerFlame.setAttribute(
            "material",
            "color: #ff2436; emissive: #ff172b; emissiveIntensity: 2.05; transparent: true; opacity: 0.92; shader: flat"
          );
          outerFlame.setAttribute(
            "animation",
            `property: scale; from: 0.92 ${(hScale * 0.88).toFixed(2)} 0.92; to: 1.22 ${(hScale * 1.34).toFixed(2)} 1.22; dir: alternate; dur: ${dur}; easing: easeInOutSine; loop: true`
          );
          flameGroup.appendChild(outerFlame);

          // Núcleo interno da chama (âmbar-alaranjado brilhante)
          const innerHeight = baseHeight * 0.62;
          const innerFlame = document.createElement("a-cone");
          innerFlame.setAttribute("radius-bottom", (baseRadius * 0.55).toFixed(2));
          innerFlame.setAttribute("radius-top", "0.012");
          innerFlame.setAttribute("height", innerHeight.toFixed(2));
          innerFlame.setAttribute("position", `0 ${(innerHeight * 0.62).toFixed(2)} 0`);
          innerFlame.setAttribute(
            "material",
            "color: #ffb347; emissive: #ff8424; emissiveIntensity: 2.3; transparent: true; opacity: 0.98; shader: flat"
          );
          innerFlame.setAttribute(
            "animation",
            `property: scale; from: 1.1 0.88 1.1; to: 0.88 1.36 0.88; dir: alternate; dur: ${Math.max(360, dur - 100)}; easing: easeInOutSine; loop: true`
          );
          flameGroup.appendChild(innerFlame);

          // Pontos de luz vermelha distribuídos ao longo de toda a circunferência
          if (i % 6 === 0) {
            const redGlow = document.createElement("a-light");
            redGlow.setAttribute("type", "point");
            redGlow.setAttribute("color", "#ff2236");
            redGlow.setAttribute("intensity", "1.45");
            redGlow.setAttribute("distance", "12.0");
            redGlow.setAttribute("position", "0 1.35 0");
            redGlow.setAttribute(
              "animation",
              `property: intensity; from: 1.05; to: 1.85; dir: alternate; dur: ${dur + 160}; easing: easeInOutSine; loop: true`
            );
            flameGroup.appendChild(redGlow);
          }

          edgeFlamesContainer.appendChild(flameGroup);
        }
      }
    }

    // Fechar overlay com tecla ESC
    document.addEventListener("keydown", (e) => {
      if (e.key === "Escape") {
        closeFullscreenImage();
        closeChapelOverlay();
      }
    });

    // Inicializar cena assim que o DOM e o A-Frame estiverem prontos
    document.addEventListener("DOMContentLoaded", () => {
      unlockAudioOnFirstInteraction();
      const sceneEl = document.querySelector("a-scene");
      if (sceneEl && sceneEl.hasLoaded) {
        initGallery();
      } else if (sceneEl) {
        sceneEl.addEventListener("loaded", initGallery);
      }
    });

    window.addEventListener("load", initGallery);
  </script>
</body>
</html>
