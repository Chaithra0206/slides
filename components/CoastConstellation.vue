<template>
  <svg
    viewBox="0 0 400 440"
    fill="none"
    xmlns="http://www.w3.org/2000/svg"
    class="select-none pointer-events-none"
  >
    <defs>
      <radialGradient id="nodeGlow" cx="50%" cy="50%" r="50%">
        <stop offset="0%" stop-color="#4ADE80" stop-opacity="0.75" />
        <stop offset="45%" stop-color="#22C55E" stop-opacity="0.22" />
        <stop offset="100%" stop-color="#22C55E" stop-opacity="0" />
      </radialGradient>
    </defs>

    <!-- Coastal DK polygon perimeter -->
    <polygon
      points="68,38 112,26 148,72 178,136 205,204 282,248 352,282 356,342 292,414 236,378 182,354 128,324 88,224 78,142"
      stroke="#4ADE80"
      stroke-opacity="0.28"
      stroke-width="1.15"
      fill="rgba(74, 222, 128, 0.015)"
    />

    <!-- Perimeter vertices -->
    <g fill="#4ADE80" fill-opacity="0.55">
      <circle cx="68" cy="38" r="2.2" />
      <circle cx="112" cy="26" r="2" />
      <circle cx="148" cy="72" r="2" />
      <circle cx="178" cy="136" r="2.2" />
      <circle cx="205" cy="204" r="2" />
      <circle cx="282" cy="248" r="2.2" />
      <circle cx="352" cy="282" r="2" />
      <circle cx="356" cy="342" r="2.2" />
      <circle cx="292" cy="414" r="2" />
      <circle cx="236" cy="378" r="2" />
      <circle cx="182" cy="354" r="2" />
      <circle cx="128" cy="324" r="2.2" />
      <circle cx="88" cy="224" r="2" />
      <circle cx="78" cy="142" r="2" />
    </g>

    <!-- Inner community constellation edges -->
    <g stroke="#4ADE80" stroke-opacity="0.34" stroke-width="1.1">
      <line x1="120" y1="98" x2="158" y2="156" />
      <line x1="120" y1="98" x2="112" y2="188" />
      <line x1="158" y1="156" x2="112" y2="188" />
      <line x1="158" y1="156" x2="146" y2="236" />
      <line x1="112" y1="188" x2="146" y2="236" />
      <line x1="146" y1="236" x2="174" y2="274" />
      <line x1="146" y1="236" x2="140" y2="314" />
      <line x1="174" y1="274" x2="140" y2="314" />
      <line x1="174" y1="274" x2="238" y2="288" />
      <line x1="174" y1="274" x2="176" y2="316" />
      <line x1="140" y1="314" x2="176" y2="316" />
      <line x1="176" y1="316" x2="238" y2="288" />
      <line x1="176" y1="316" x2="218" y2="342" />
      <line x1="238" y1="288" x2="218" y2="342" />
      <line x1="218" y1="342" x2="262" y2="386" />
    </g>

    <!-- Glowing network nodes -->
    <g>
      <circle cx="120" cy="98" r="16" fill="url(#nodeGlow)" />
      <circle cx="120" cy="98" r="4" fill="#4ADE80" fill-opacity="0.85" />

      <circle cx="158" cy="156" r="16" fill="url(#nodeGlow)" />
      <circle cx="158" cy="156" r="3.8" fill="#4ADE80" fill-opacity="0.85" />

      <circle cx="112" cy="188" r="14" fill="url(#nodeGlow)" />
      <circle cx="112" cy="188" r="3.4" fill="#4ADE80" fill-opacity="0.8" />

      <circle cx="146" cy="236" r="14" fill="url(#nodeGlow)" />
      <circle cx="146" cy="236" r="3.4" fill="#4ADE80" fill-opacity="0.8" />

      <circle cx="174" cy="274" r="17" fill="url(#nodeGlow)" />
      <circle cx="174" cy="274" r="4.2" fill="#4ADE80" fill-opacity="0.9" />

      <circle cx="140" cy="314" r="16" fill="url(#nodeGlow)" />
      <circle cx="140" cy="314" r="3.8" fill="#4ADE80" fill-opacity="0.85" />

      <circle cx="176" cy="316" r="13" fill="url(#nodeGlow)" />
      <circle cx="176" cy="316" r="3.2" fill="#4ADE80" fill-opacity="0.8" />

      <circle cx="238" cy="288" r="14" fill="url(#nodeGlow)" />
      <circle cx="238" cy="288" r="3.4" fill="#4ADE80" fill-opacity="0.8" />

      <circle cx="218" cy="342" r="15" fill="url(#nodeGlow)" />
      <circle cx="218" cy="342" r="3.8" fill="#4ADE80" fill-opacity="0.85" />

      <circle cx="262" cy="386" r="17" fill="url(#nodeGlow)" />
      <circle cx="262" cy="386" r="4" fill="#4ADE80" fill-opacity="0.9" />
    </g>
  </svg>
</template>
