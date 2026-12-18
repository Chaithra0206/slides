---
theme: default
layout: default
title: "Hire Me. by DK24 — Get hired for what you build"
info: |
  FOSS Open Source Community presentation for Hire Me. by DK24.
  Built by students from COSC, Sceptix, and SOSC.
fonts:
  sans: Plus Jakarta Sans
  mono: JetBrains Mono
class: text-left
highlighter: shiki
drawings:
  persist: false
transition: fade
css: unocss
---

<DkChrome index="01" />

<NetworkMesh :nodes="54" :max-dist="168" :seed="24" :opacity="0.88" />

<div class="relative z-10 flex flex-col items-start text-left max-w-xl" style="margin-left: 0 !important; margin-right: auto !important;">
<h1 v-motion :initial="{ opacity: 0, y: 16 }" :enter="{ opacity: 1, y: 0, transition: { duration: 480 } }" class="text-7xl font-extrabold tracking-tight text-white mb-4 leading-none whitespace-nowrap">
Hire Me<span class="inline-block w-3 h-3 bg-[#4ADE80] ml-1 align-baseline"></span>
</h1>
<div v-motion :initial="{ opacity: 0, y: 12 }" :enter="{ opacity: 1, y: 0, transition: { duration: 450, delay: 90 } }" class="flex items-center gap-3 mb-7 whitespace-nowrap">
<span class="text-lg font-mono uppercase tracking-[0.18em] dk-muted">powered by</span>
<img src="/dk24-logo.png" alt="DK24" class="h-7 w-auto object-contain" />
</div>
<p v-motion :initial="{ opacity: 0, y: 12 }" :enter="{ opacity: 1, y: 0, transition: { duration: 460, delay: 170 } }" class="text-2xl font-semibold text-white whitespace-nowrap">
Get hired for <span class="dk-green">what you build.</span>
</p>
</div>

<!--
Welcome everyone! Today we want to tell you the story of how Hire Me. by DK24 came to life across three student communities in Mangaluru–Udupi.
-->

---
---

<DkChrome index="02" tag="Chapter 01 · The Spark" />

<div class="flex flex-col justify-center">
<h1 v-motion :initial="{ opacity: 0, y: 18 }" :enter="{ opacity: 1, y: 0, transition: { duration: 450 } }" class="text-4xl font-bold mb-6">
A random chat in core —<br />
<span class="dk-green">then one message changed it.</span>
</h1>
<div v-click class="dk-card dk-card-accent flex flex-col gap-3 py-5 px-6 max-w-2xl mb-5">
<div class="flex items-center justify-between text-xs">
<div class="flex items-center gap-2.5">
<img src="/deveesh.png" alt="Deveesh Shetty" class="w-7 h-7 rounded-full object-cover object-top border border-[#4ADE80]/40 shrink-0" />
<span class="font-semibold dk-green text-sm">Deveesh Shetty</span>
</div>
<span class="font-mono text-[11px] dk-muted">04/07 · 7:50 PM</span>
</div>
<p class="text-base text-[#E6ECE9] leading-relaxed">
"We have another interesting project to build — a job portal and Hire Me platform. There is a need in the region for it."
</p>
</div>
<div v-click class="flex items-center gap-2.5 text-xs dk-muted">
<lucide-arrow-right class="w-4 h-4 dk-green shrink-0" />
<span>One goal: build a real hiring platform for <strong class="text-white">Mangaluru–Udupi</strong>.</span>
</div>
</div>

<!--
It really started as a random conversation in the DK24 core group. One evening, Deveesh casually dropped "we have one more project to build" — a regional job portal and Hire Me platform. Minutes later, Aditya pointed out that startups were already dropping internship needs right in the WhatsApp group while our students had the skills. That turned into a mission to build something real for Mangaluru–Udupi.
-->

---
---

<DkChrome index="03" tag="Chapter 02 · The Problem" />

<div class="flex flex-col justify-center">
<h1 v-motion :initial="{ opacity: 0, y: 18 }" :enter="{ opacity: 1, y: 0, transition: { duration: 450 } }" class="text-4xl font-bold mb-6">
Mangaluru has the talent.<br />
<span class="dk-green">The bridge is missing.</span>
</h1>
<div class="grid grid-cols-2 gap-4">
<div v-click class="dk-card flex items-start gap-3.5 py-4 px-5">
<div class="w-9 h-9 rounded-lg bg-[#4ADE80]/10 border border-[#4ADE80]/25 flex items-center justify-center shrink-0 mt-0.5">
<lucide-map-pin-off class="w-4 h-4 dk-green" />
</div>
<div>
<div class="text-sm font-semibold text-white mb-1">Talent leaves the coast</div>
<p class="text-xs dk-muted leading-relaxed m-0">Skilled graduates move to Bengaluru right after college because local roles are hard to discover.</p>
</div>
</div>
<div v-click class="dk-card flex items-start gap-3.5 py-4 px-5">
<div class="w-9 h-9 rounded-lg bg-[#4ADE80]/10 border border-[#4ADE80]/25 flex items-center justify-center shrink-0 mt-0.5">
<lucide-search-x class="w-4 h-4 dk-green" />
</div>
<div>
<div class="text-sm font-semibold text-white mb-1">Startups hire in the dark</div>
<p class="text-xs dk-muted leading-relaxed m-0">Local startups and tech teams lack a fast, trusted way to reach vetted interns and freshers nearby.</p>
</div>
</div>
<div v-click class="dk-card flex items-start gap-3.5 py-4 px-5">
<div class="w-9 h-9 rounded-lg bg-[#4ADE80]/10 border border-[#4ADE80]/25 flex items-center justify-center shrink-0 mt-0.5">
<lucide-message-square-warning class="w-4 h-4 dk-green" />
</div>
<div>
<div class="text-sm font-semibold text-white mb-1">Buried in WhatsApp forwards</div>
<p class="text-xs dk-muted leading-relaxed m-0">Internship and hiring asks get lost across random college groups, DMs, and forwarded threads.</p>
</div>
</div>
<div v-click class="dk-card flex items-start gap-3.5 py-4 px-5">
<div class="w-9 h-9 rounded-lg bg-[#4ADE80]/10 border border-[#4ADE80]/25 flex items-center justify-center shrink-0 mt-0.5">
<lucide-file-x class="w-4 h-4 dk-green" />
</div>
<div>
<div class="text-sm font-semibold text-white mb-1">Resumes hide real builders</div>
<p class="text-xs dk-muted leading-relaxed m-0">Keyword job boards ignore students shipping real code, open-source work, and hackathon wins.</p>
</div>
</div>
</div>
</div>

<!--
These are the real gaps we kept seeing in Mangaluru–Udupi: skilled students leave for Bengaluru because local opportunities stay invisible, startups struggle to find vetted local interns, leads get lost in WhatsApp forwards, and generic resumes hide the people who actually build.
-->

---
---

<DkChrome index="04" tag="Chapter 03 · The Network" />

<div class="flex flex-col justify-center">
<h1 v-motion :initial="{ opacity: 0, y: 18 }" :enter="{ opacity: 1, y: 0, transition: { duration: 450 } }" class="text-4xl font-bold mb-2">
Three communities, <span class="dk-green">one consortium.</span>
</h1>
<p v-motion :initial="{ opacity: 0, y: 12 }" :enter="{ opacity: 1, y: 0, transition: { duration: 450, delay: 90 } }" class="text-sm dk-muted mb-4">
Three independent campus communities united under DK24.
</p>
<div v-motion :initial="{ opacity: 0, y: 14 }" :enter="{ opacity: 1, y: 0, transition: { duration: 500, delay: 140 } }">
<ClubWave />
</div>
</div>

<!--
And we already had the network to solve it: COSC, Sceptix, and SOSC united under DK24 — built on collaboration, learning in public, and shipping real solutions together.
-->

---
---

<DkChrome index="05" tag="Chapter 04 · What We Built" />

<div class="grid grid-cols-12 gap-6 items-center">
<div class="col-span-5 flex flex-col justify-center">
<h1 v-motion :initial="{ opacity: 0, y: 18 }" :enter="{ opacity: 1, y: 0, transition: { duration: 450 } }" class="text-4xl font-bold mb-3 leading-tight">
So we built<br />
<span class="dk-green">Hire Me.</span>
</h1>
<p v-motion :initial="{ opacity: 0, y: 12 }" :enter="{ opacity: 1, y: 0, transition: { duration: 450, delay: 90 } }" class="text-base dk-muted leading-relaxed">
A hiring portal where companies find students by the work they have built.
</p>
</div>
<div v-motion :initial="{ opacity: 0, x: 20, scale: 0.98 }" :enter="{ opacity: 1, x: 0, scale: 1, transition: { duration: 500, delay: 140 } }" class="col-span-7 rounded-xl overflow-hidden border border-[#4ADE80]/25 bg-[#060a08] shadow-[0_24px_60px_-18px_rgba(0,0,0,0.85)]">
<div class="flex items-center justify-between px-3.5 py-2 bg-[#0d1712] border-b border-white/5">
<div class="flex items-center gap-1.5">
<span class="w-2.5 h-2.5 rounded-full bg-white/15"></span>
<span class="w-2.5 h-2.5 rounded-full bg-white/15"></span>
<span class="w-2.5 h-2.5 rounded-full bg-[#4ADE80]/70"></span>
</div>
<span class="font-mono text-[10px] dk-muted tracking-wide">hire.dk24.org</span>
<span class="w-8"></span>
</div>
<video src="/hireme.mp4" autoplay loop muted playsinline controls class="w-full block max-h-[340px] object-contain bg-black"></video>
</div>
</div>

<!--
So we built Hire Me. around three pillars: proof of work front and center, a meaningful DK24 Verified community badge, and a direct hiring pipeline for startups — from prototypes to full-time roles.
-->

---
---

<DkChrome index="06" tag="How It Works" />

<JourneySteps />

<!--
From Google sign-in to role selection, profile setup with skills and projects, USN verification against DK24 club membership, and tracking applications or candidates — the entire flow lives in one place.
-->

---
---

<DkChrome index="07" tag="Verification" />

<div class="grid grid-cols-12 gap-6 items-center">
<div class="col-span-5 flex flex-col justify-center">
<h1 v-motion :initial="{ opacity: 0, y: 18 }" :enter="{ opacity: 1, y: 0, transition: { duration: 450 } }" class="text-4xl font-bold mb-3 leading-tight">
Verification that<br />
<span class="dk-green">carries real weight.</span>
</h1>
<p v-motion :initial="{ opacity: 0, y: 12 }" :enter="{ opacity: 1, y: 0, transition: { duration: 450, delay: 90 } }" class="text-base dk-muted leading-relaxed">
Submit your USN — matched to DK24 club membership (with admin review fallback) to unlock your verified badge.
</p>
</div>
<div v-motion :initial="{ opacity: 0, x: 20, scale: 0.98 }" :enter="{ opacity: 1, x: 0, scale: 1, transition: { duration: 500, delay: 140 } }" class="col-span-7 rounded-xl overflow-hidden border border-[#4ADE80]/25 bg-[#060a08] shadow-[0_24px_60px_-18px_rgba(0,0,0,0.85)]">
<div class="flex items-center justify-between px-3.5 py-2 bg-[#0d1712] border-b border-white/5">
<div class="flex items-center gap-1.5">
<span class="w-2.5 h-2.5 rounded-full bg-white/15"></span>
<span class="w-2.5 h-2.5 rounded-full bg-white/15"></span>
<span class="w-2.5 h-2.5 rounded-full bg-[#4ADE80]/70"></span>
</div>
<span class="font-mono text-[10px] dk-muted tracking-wide">hire.dk24.org</span>
<span class="w-8"></span>
</div>
<video src="/verfication.mp4" autoplay loop muted playsinline controls class="w-full block max-h-[340px] object-contain bg-black"></video>
</div>
</div>

<!--
When a student submits their USN, it is matched directly against DK24 member club rosters. Unmatched requests route to an admin review queue, ensuring legitimate members get verified while preserving the badge's high bar.
-->

---
---

<DkChrome index="08" tag="For Students" />

<div class="flex flex-col justify-center">
<h1 v-motion :initial="{ opacity: 0, y: 18 }" :enter="{ opacity: 1, y: 0, transition: { duration: 450 } }" class="text-4xl font-bold mb-7">
Built for students <span class="dk-green">who ship.</span>
</h1>
<div class="grid grid-cols-2 gap-4">
<div v-click class="dk-card flex items-center gap-3.5 py-5">
<lucide-folder-git-2 class="w-5 h-5 dk-green shrink-0" />
<div>
<h3 class="text-base font-semibold text-white mb-0.5">Show What You Built</h3>
<p class="text-xs dk-muted">Projects, GitHub repos &amp; hackathon wins.</p>
</div>
</div>
<div v-click class="dk-card flex items-center gap-3.5 py-5">
<lucide-sliders-horizontal class="w-5 h-5 dk-green shrink-0" />
<div>
<h3 class="text-base font-semibold text-white mb-0.5">Filter the Right Roles</h3>
<p class="text-xs dk-muted">Search by role type &amp; work model.</p>
</div>
</div>
<div v-click class="dk-card flex items-center gap-3.5 py-5">
<lucide-activity class="w-5 h-5 dk-green shrink-0" />
<div>
<h3 class="text-base font-semibold text-white mb-0.5">Track Every Stage</h3>
<p class="text-xs dk-muted">No black holes — live progress at a glance.</p>
</div>
</div>
<div v-click class="dk-card flex items-center gap-3.5 py-5">
<lucide-bell class="w-5 h-5 dk-green shrink-0" />
<div>
<h3 class="text-base font-semibold text-white mb-0.5">Timely Updates</h3>
<p class="text-xs dk-muted">Alerts on new roles &amp; status changes.</p>
</div>
</div>
</div>
</div>

<!--
Students get a clean portfolio-style profile for their builds, filters by role type and work model, and real-time visibility into where every application stands.
-->

---
---

<DkChrome index="09" tag="Recruiter Dashboard" />

<div class="flex flex-col justify-center">
<div v-motion :initial="{ opacity: 0, y: 16 }" :enter="{ opacity: 1, y: 0, transition: { duration: 450 } }" class="flex items-end justify-between mb-3.5">
<h1 class="text-3xl font-bold">
Hire verified talent <span class="dk-green">in minutes.</span>
</h1>
<span class="text-xs dk-muted">Skills · Grad year · DK24 status</span>
</div>
<div v-motion :initial="{ opacity: 0, y: 20, scale: 0.98 }" :enter="{ opacity: 1, y: 0, scale: 1, transition: { duration: 520, delay: 120 } }" class="dk-card dk-card-accent p-4 flex flex-col gap-2.5">
<div class="flex items-center justify-between border-b border-white/10 pb-2.5">
<div class="flex items-center gap-2.5">
<div class="w-7 h-7 rounded-md bg-[#4ADE80]/15 border border-[#4ADE80]/40 dk-green text-xs font-bold flex items-center justify-center">
DK
</div>
<div class="text-xs font-semibold text-white flex items-center gap-2">
<span>Recruiter Dashboard</span>
<span class="w-1.5 h-1.5 rounded-full bg-[#4ADE80] dk-pulse"></span>
</div>
</div>
<div class="flex gap-2 text-[11px]">
<span class="px-2.5 py-1 rounded bg-white/5 text-white border border-white/10">Find Candidates</span>
<span class="px-2.5 py-1 rounded bg-[#4ADE80]/15 dk-green border border-[#4ADE80]/35">Post Role</span>
</div>
</div>
<div class="grid grid-cols-3 gap-3 text-xs">
<div class="bg-[#060A08]/80 border border-white/8 rounded-lg p-2.5">
<div class="dk-muted text-[11px]">Active Jobs</div>
<div class="text-lg font-bold text-white">2</div>
</div>
<div class="bg-[#060A08]/80 border border-white/8 rounded-lg p-2.5">
<div class="dk-muted text-[11px]">Applicants</div>
<div class="text-lg font-bold text-white">2</div>
</div>
<div class="bg-[#060A08]/80 border border-white/8 rounded-lg p-2.5">
<div class="dk-muted text-[11px]">Pending</div>
<div class="text-lg font-bold dk-green">1</div>
</div>
</div>
<div class="flex items-center gap-2 text-[11px] dk-muted pt-0.5">
<span class="px-2 py-0.5 rounded bg-white/8 text-white">Applied 0</span>
<span class="text-white">Under Review 1</span>
<span>Shortlisted 0</span>
<span class="dk-green font-semibold">Accepted 1</span>
<span>Rejected 0</span>
</div>
<div v-click class="bg-[#060A08]/85 border border-[#4ADE80]/30 rounded-lg p-3 flex items-center justify-between">
<div class="flex items-center gap-3">
<div class="w-8 h-8 rounded-full bg-[#4ADE80]/15 border border-[#4ADE80]/40 dk-green text-xs font-bold flex items-center justify-center">
KH
</div>
<div>
<div class="text-xs font-semibold text-white flex items-center gap-2">
Kaushik H S
<span class="px-1.5 py-0.5 rounded bg-[#4ADE80]/15 dk-green text-[10px]">DK24 Verified</span>
<span class="px-1.5 py-0.5 rounded bg-white/10 text-white text-[10px]">Accepted</span>
</div>
<div class="text-[11px] dk-muted">SDE Intern · Class of 2026</div>
</div>
</div>
<div class="flex gap-2 text-[11px]">
<span class="px-2 py-1 rounded bg-white/5 text-white border border-white/10">Profile</span>
<span class="px-2 py-1 rounded bg-[#4ADE80]/15 dk-green border border-[#4ADE80]/35">Contact</span>
</div>
</div>
</div>
</div>

<!--
On the recruiter side, teams filter by skills, graduation year, and DK24 status, and move applicants through Applied, Under Review, Shortlisted, Accepted, and Rejected.
-->

---
---

<DkChrome index="10" tag="FOSS & Ops" />

<div class="flex flex-col justify-center">
<h1 v-motion :initial="{ opacity: 0, y: 18 }" :enter="{ opacity: 1, y: 0, transition: { duration: 450 } }" class="text-4xl font-bold mb-7">
Built with<br />
<span class="dk-green">open-source values.</span>
</h1>
<div class="grid grid-cols-3 gap-4">
<div v-click class="dk-card flex flex-col gap-2.5 py-5">
<lucide-terminal class="w-5 h-5 dk-green" />
<h3 class="text-base font-semibold text-white">Proof Over Credentials</h3>
<p class="text-xs dk-muted leading-relaxed">Judge builders by commits, shipped projects &amp; wins.</p>
</div>
<div v-click class="dk-card flex flex-col gap-2.5 py-5">
<lucide-file-spreadsheet class="w-5 h-5 dk-green" />
<h3 class="text-base font-semibold text-white">Low-Friction Club Ops</h3>
<p class="text-xs dk-muted leading-relaxed">Add members individually or bulk import via CSV.</p>
</div>
<div v-click class="dk-card dk-card-accent flex flex-col gap-2.5 py-5">
<lucide-sprout class="w-5 h-5 dk-green" />
<h3 class="text-base font-semibold text-white">Coastal Tech Flywheel</h3>
<p class="text-xs text-[#D6DFDA] leading-relaxed">Local startups hire &amp; grow local student builders.</p>
</div>
</div>
</div>

<!--
Club admins can add members individually or bulk import a CSV and review unmatched USN requests. Meanwhile, rewarding learning in public strengthens the regional open-source and startup ecosystem.
-->

---
---

<DkChrome index="11" tag="The Team" />

<div class="grid grid-cols-12 gap-7 items-center">
<div v-motion :initial="{ opacity: 0, x: -20 }" :enter="{ opacity: 1, x: 0, transition: { duration: 480 } }" class="col-span-4 flex flex-col justify-center py-2">
<h1 class="text-3xl font-bold mb-4 leading-tight">
Built by<br />
<span class="dk-green whitespace-nowrap">3 communities.</span>
</h1>
<div class="flex items-center gap-3 mb-6 pb-5 border-b border-white/10">
<img src="/logos/cosc.jpg" alt="COSC" class="w-7 h-7 rounded object-cover bg-white" />
<img src="/logos/spectix.jpeg" alt="Sceptix" class="w-7 h-7 rounded object-cover bg-[#e5e5e5]" />
<img src="/logos/sosc.png" alt="SOSC" class="w-7 h-7 rounded object-cover" />
</div>
<div class="text-[10px] font-mono uppercase tracking-widest dk-muted mb-3">Guided By</div>
<div class="flex flex-col gap-3">
<div class="flex items-center gap-3">
<img src="/deveesh.png" alt="Deveesh Shetty" class="w-10 h-10 rounded-full object-cover object-top border border-[#4ADE80]/50 shadow-md shrink-0" />
<div>
<div class="text-sm font-semibold text-white">Deveesh Shetty</div>
<div class="text-[11px] dk-muted">Project Guide</div>
</div>
</div>
<div class="flex items-center gap-3">
<img src="/aditya.jpg" alt="Aditya Poonja" class="w-10 h-10 rounded-full object-cover object-top border border-[#4ADE80]/50 shadow-md shrink-0" />
<div>
<div class="text-sm font-semibold text-white">Aditya Poonja</div>
<div class="text-[11px] dk-muted">Project Guide</div>
</div>
</div>
</div>
</div>
<div class="col-span-8 flex flex-col gap-4">
<div v-motion :initial="{ opacity: 0, y: 16 }" :enter="{ opacity: 1, y: 0, transition: { duration: 480, delay: 120 } }" class="dk-card dk-card-accent p-4 flex flex-col gap-3">
<div class="flex items-center justify-between border-b border-white/10 pb-2.5">
<div class="flex items-center gap-2.5">
<lucide-server class="w-4 h-4 dk-green" />
<span class="text-sm font-semibold text-white">Backend</span>
</div>
<div class="flex items-center gap-2 px-2.5 py-1 rounded-full bg-[#4ADE80]/15 border border-[#4ADE80]/35">
<span class="text-[10px] font-mono uppercase dk-green">Lead</span>
<span class="text-xs font-bold text-white">Kaushik H S</span>
</div>
</div>
<div class="flex flex-wrap gap-2 text-xs">
<span class="px-2.5 py-1 rounded-md bg-[#060A08]/80 border border-white/12 text-white">Ashleen D'silva</span>
<span class="px-2.5 py-1 rounded-md bg-[#060A08]/80 border border-white/12 text-white">Aneesh Hebbar</span>
<span class="px-2.5 py-1 rounded-md bg-[#060A08]/80 border border-white/12 text-white">Ananya ASA</span>
<span class="px-2.5 py-1 rounded-md bg-[#060A08]/80 border border-white/12 text-white">Ashwil Colaco</span>
<span class="px-2.5 py-1 rounded-md bg-[#060A08]/80 border border-white/12 text-white">Carl Pinto</span>
<span class="px-2.5 py-1 rounded-md bg-[#060A08]/80 border border-white/12 text-white">Dion Lobo</span>
<span class="px-2.5 py-1 rounded-md bg-[#060A08]/80 border border-white/12 text-white">Minora Dias</span>
<span class="px-2.5 py-1 rounded-md bg-[#060A08]/80 border border-white/12 text-white">Poornachandra Shetty</span>
<span class="px-2.5 py-1 rounded-md bg-[#060A08]/80 border border-white/12 text-white">Pranam N Kotian</span>
<span class="px-2.5 py-1 rounded-md bg-[#060A08]/80 border border-white/12 text-white">Vernon</span>
</div>
</div>
<div v-motion :initial="{ opacity: 0, y: 16 }" :enter="{ opacity: 1, y: 0, transition: { duration: 480, delay: 220 } }" class="dk-card p-4 flex flex-col gap-3">
<div class="flex items-center justify-between border-b border-white/10 pb-2.5">
<div class="flex items-center gap-2.5">
<lucide-layout class="w-4 h-4 dk-green" />
<span class="text-sm font-semibold text-white">Frontend</span>
</div>
<div class="flex items-center gap-2 px-2.5 py-1 rounded-full bg-[#4ADE80]/15 border border-[#4ADE80]/35">
<span class="text-[10px] font-mono uppercase dk-green">Lead</span>
<span class="text-xs font-bold text-white">Chaithra S</span>
</div>
</div>
<div class="flex flex-wrap gap-2 text-xs">
<span class="px-2.5 py-1 rounded-md bg-[#060A08]/80 border border-white/12 text-white">Tanushree</span>
<span class="px-2.5 py-1 rounded-md bg-[#060A08]/80 border border-white/12 text-white">Anvesha Shetty</span>
<span class="px-2.5 py-1 rounded-md bg-[#060A08]/80 border border-white/12 text-white">Elfrida Anisha Vegus</span>
<span class="px-2.5 py-1 rounded-md bg-[#060A08]/80 border border-white/12 text-white">Reeshal D’Mello</span>
<span class="px-2.5 py-1 rounded-md bg-[#060A08]/80 border border-white/12 text-white">Saanvi Shetty</span>
<span class="px-2.5 py-1 rounded-md bg-[#060A08]/80 border border-white/12 text-white">Soniya Kolvekar</span>
<span class="px-2.5 py-1 rounded-md bg-[#060A08]/80 border border-white/12 text-white">Vaishal</span>
</div>
</div>
</div>
</div>

<!--
Hire Me was built across two tracks — an 8-member Frontend team crafting the UI, student profiles, and dashboards, and an 11-member Backend team building the APIs, USN verification, and hiring pipeline — under the guidance of Deveesh Shetty and Aditya Poonja.
-->

---
---

<DkChrome index="12" tag="Track Record" />

<div class="grid grid-cols-12 gap-6 items-center">
<div v-motion :initial="{ opacity: 0, x: -20, scale: 0.97 }" :enter="{ opacity: 1, x: 0, scale: 1, transition: { duration: 520 } }" class="col-span-4 flex items-center justify-center">
<div class="rounded-2xl overflow-hidden border border-[#4ADE80]/25 bg-[#0B130F] shadow-2xl aspect-[410/558] max-h-[370px] w-full">
<img src="/voting.png" alt="Coastal Startup Fest 2026 voting app" class="w-full h-full object-cover block" />
</div>
</div>
<div class="col-span-8 flex flex-col justify-center">
<h1 v-motion :initial="{ opacity: 0, y: 16 }" :enter="{ opacity: 1, y: 0, transition: { duration: 460, delay: 80 } }" class="text-3xl font-bold mb-2.5 leading-tight">
Coastal Startup Fest<br />
<span class="dk-green">2026 voting.</span>
</h1>
<p v-motion :initial="{ opacity: 0, y: 12 }" :enter="{ opacity: 1, y: 0, transition: { duration: 460, delay: 140 } }" class="text-sm dk-muted mb-4">
Built in <span class="text-white font-medium">5 days</span> for AIC Nitte : People's Choice stall voting.
</p>
<div v-motion :initial="{ opacity: 0 }" :enter="{ opacity: 1, transition: { duration: 460, delay: 200 } }" class="flex items-center gap-4 mb-4">
<span class="text-[11px] font-mono dk-muted">BUILT BY</span>
<div class="flex items-center gap-2">
<img src="/logos/cosc.jpg" alt="COSC" class="w-6 h-6 rounded object-cover bg-white" />
<span class="text-xs font-semibold text-white">COSC</span>
</div>
<div class="flex items-center gap-2">
<img src="/logos/spectix.jpeg" alt="Sceptix" class="w-6 h-6 rounded object-cover bg-[#e5e5e5]" />
<span class="text-xs font-semibold text-white">Sceptix</span>
</div>
<div class="flex items-center gap-2">
<img src="/logos/sosc.png" alt="SOSC" class="w-6 h-6 rounded object-cover" />
<span class="text-xs font-semibold text-white">SOSC</span>
</div>
</div>
<div v-motion :initial="{ opacity: 0, y: 16 }" :enter="{ opacity: 1, y: 0, transition: { duration: 500, delay: 260 } }" class="grid grid-cols-2 gap-3.5">
<div class="rounded-xl overflow-hidden border border-white/12 bg-[#0B130F] h-40 shadow-lg">
<img src="/voting-stall.jpg" alt="QR voting stand at startup stall" class="w-full h-full object-cover object-center" />
</div>
<div class="rounded-xl overflow-hidden border border-white/12 bg-[#0B130F] h-40 shadow-lg">
<img src="/voting_team.jpeg" alt="Students behind the voting app" class="w-full h-full object-cover object-[50%_36%]" />
</div>
</div>
</div>
</div>

<!--
Before Hire Me, our communities proved how fast we ship together. When AIC Nitte needed live People's Choice voting for startup stalls at Coastal Startup Fest 2026, students from all three clubs teamed up and shipped it in five days.
-->

---
---

<DkChrome index="13" tag="Q & A" />

<NetworkMesh :nodes="52" :max-dist="165" :seed="77" :opacity="0.85" />

<div class="relative z-10 flex flex-col justify-center max-w-3xl">
<div v-motion :initial="{ opacity: 0, y: 12 }" :enter="{ opacity: 1, y: 0, transition: { duration: 420 } }" class="flex items-baseline gap-2.5 mb-6">
<span class="text-2xl font-bold tracking-tight text-white">Hire Me<span class="inline-block w-1.5 h-1.5 bg-[#4ADE80] ml-0.5 align-baseline"></span></span>
<span class="text-base dk-muted font-normal">by</span>
<img src="/dk24-logo.png" alt="DK24" class="h-4 w-auto object-contain self-center translate-y-[1px]" />
</div>
<h1 v-motion :initial="{ opacity: 0, y: 20 }" :enter="{ opacity: 1, y: 0, transition: { duration: 520, delay: 90 } }" class="text-6xl font-bold mb-4 leading-tight">
Thank you.<br />
<span class="dk-green">Let's build together.</span>
</h1>
<p v-motion :initial="{ opacity: 0, y: 14 }" :enter="{ opacity: 1, y: 0, transition: { duration: 480, delay: 180 } }" class="text-base dk-muted mb-7">
Questions or ideas? Let's chat.
</p>
<div v-motion :initial="{ opacity: 0 }" :enter="{ opacity: 1, transition: { duration: 480, delay: 260 } }" class="flex items-center justify-between max-w-xl pt-4 border-t border-white/10">
<div class="flex items-center gap-4 text-xs font-mono">
<span class="dk-green">hire.dk24.org</span>
</div>
<div class="flex items-center gap-3">
<img src="/logos/cosc.jpg" alt="COSC" class="w-6 h-6 rounded object-cover bg-white" />
<img src="/logos/spectix.jpeg" alt="Sceptix" class="w-6 h-6 rounded object-cover bg-[#e5e5e5]" />
<img src="/logos/sosc.png" alt="SOSC" class="w-6 h-6 rounded object-cover" />
</div>
</div>
</div>

<!--
Thank you all for listening! We'd love to hear your questions, feedback, or ideas for collaboration. Check out hire.dk24.org and come say hi!
-->
