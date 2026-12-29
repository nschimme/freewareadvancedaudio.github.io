<template>
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 880 540" role="img" aria-labelledby="ttl dsc" style="width:100%;height:auto">
  <title id="ttl">How the AAC profiles stack, and which to pick</title>
  <desc id="dsc">HE-AAC v1 and v2 are AAC-LC with SBR and PS sidecars bolted on top. USAC, also called xHE-AAC, keeps the same tools plus a speech core and dynamic range control inside one core, and its auto mode is internal to the encoder. Below: AAC-LC wins at 128 kbps and up where profiles converge, HE-AAC v1 at 16-96 kbps, HE-AAC v2 at 16-24 kbps, xHE-AAC at 12-64 kbps for speech or mixed content. The bottom strip maps each profile onto the bitrate axis: the ranges overlap and the profiles converge above 128 kbps.</desc>

  <text class="h" x="60" y="30">Sidecar profiles: tools bolted onto an AAC-LC core</text>
  <rect class="f b" x="60" y="46" width="210" height="52" rx="8"/>
  <text class="t" x="80" y="68">PS</text>
  <text class="s" x="80" y="86">parametric stereo</text>
  <rect class="f b" x="60" y="106" width="210" height="52" rx="8"/>
  <text class="t" x="80" y="128">SBR</text>
  <text class="s" x="80" y="146">bandwidth extension</text>
  <rect class="f b" x="60" y="166" width="210" height="52" rx="8"/>
  <text class="t" x="80" y="188">AAC-LC core</text>
  <text class="s" x="80" y="206">MDCT transform</text>
  <path class="c" d="M270 72h24"/>
  <text class="s" x="302" y="76">HE-AAC v2 = LC + SBR + PS</text>
  <path class="c" d="M270 132h24"/>
  <text class="s" x="302" y="136">HE-AAC v1 = LC + SBR</text>
  <path class="c" d="M270 192h24"/>
  <text class="s" x="302" y="196">AAC-LC = core only · stereo, 32 kHz and up</text>

  <text class="h" x="60" y="262">Unified profile: the same tools inside one core</text>
  <rect class="f b" x="60" y="278" width="650" height="88" rx="8"/>
  <text class="t" x="80" y="302">USAC (xHE-AAC)</text>
  <rect class="b" x="80" y="312" width="150" height="44" rx="6"/>
  <text class="s" x="94" y="330">AAC / TCX</text>
  <text class="s" x="94" y="346">music core</text>
  <rect class="b" x="242" y="312" width="90" height="44" rx="6"/>
  <text class="s" x="256" y="330">SBR</text>
  <text class="s" x="256" y="346">inside</text>
  <rect class="b" x="344" y="312" width="90" height="44" rx="6"/>
  <text class="s" x="358" y="330">PS</text>
  <text class="s" x="358" y="346">inside</text>
  <rect class="b" x="446" y="312" width="130" height="44" rx="6"/>
  <text class="s" x="460" y="330">speech core</text>
  <text class="s" x="460" y="346">low bitrates</text>
  <rect class="b" x="588" y="312" width="100" height="44" rx="6"/>
  <text class="s" x="602" y="330">uniDRC</text>
  <text class="s" x="602" y="346">loudness</text>
  <text class="s" x="730" y="300">Auto is internal:</text>
  <text class="s" x="730" y="318">the encoder switches</text>
  <text class="s" x="730" y="336">core per frame.</text>

  <text class="h" x="60" y="398">Where each wins (stereo, 48 kHz)</text>
  <text class="t" x="60" y="426">xHE-AAC</text>
  <rect class="f b" x="170" y="414" width="331" height="16" rx="8"/>
  <text class="t" x="60" y="450">HE-AAC v2</text>
  <rect class="f b" x="227" y="438" width="80" height="16" rx="8"/>
  <text class="t" x="60" y="474">HE-AAC v1</text>
  <rect class="f b" x="227" y="462" width="355" height="16" rx="8"/>
  <text class="t" x="60" y="498">AAC-LC</text>
  <rect class="f b" x="639" y="486" width="181" height="16" rx="8"/>
  <path class="c" d="M170 512h650"/>
  <text class="s" x="170" y="530" text-anchor="start">12</text>
  <text class="s" x="307" y="530" text-anchor="middle">24</text>
  <text class="s" x="501" y="530" text-anchor="middle">64</text>
  <text class="s" x="639" y="530" text-anchor="middle">128</text>
  <text class="s" x="820" y="530" text-anchor="end">320 kbps</text>
</svg>
</template>

<style scoped>
.t { font: 600 16px system-ui, sans-serif; fill: currentColor; }
.s { font: 400 13.5px system-ui, sans-serif; fill: currentColor; opacity: .75; }
.h { font: 700 14px system-ui, sans-serif; fill: currentColor; }
.b { fill: none; stroke: currentColor; stroke-opacity: .55; stroke-width: 1.5; }
.f { fill: currentColor; opacity: .07; }
.c { stroke: currentColor; stroke-opacity: .35; stroke-width: 1; fill: none; }
</style>
