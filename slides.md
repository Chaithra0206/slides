---
theme: default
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
transition: slide-left
css: unocss
---

<DkChrome index="01" />

<div class="flex flex-col justify-center max-w-3xl">
<div v-motion :initial="{ opacity: 0, y: 12 }" :enter="{ opacity: 1, y: 0, transition: { duration: 420 } }" class="flex items-baseline gap-2.5 mb-6">
<span class="text-2xl font-bold tracking-tight text-white">Hire Me<span class="inline-block w-1.5 h-1.5 bg-[#4ADE80] ml-0.5 align-baseline"></span></span>
<span class="text-base dk-muted font-normal">by</span>
<img src="/dk24-logo.png" alt="DK24" class="h-4 w-auto object-contain self-center translate-y-[1px]" />
</div>
<h1 v-motion :initial="{ opacity: 0, y: 20 }" :enter="{ opacity: 1, y: 0, transition: { duration: 520, delay: 90 } }" class="text-6xl font-bold mb-5">
Get hired for<br />
<span class="dk-green">what you build.</span>
</h1>
<p v-motion :initial="{ opacity: 0, y: 16 }" :enter="{ opacity: 1, y: 0, transition: { duration: 500, delay: 180 } }" class="text-lg dk-muted max-w-xl mb-7">
Internships &amp; fresher roles for the Mangaluru–Udupi ecosystem.
</p>
<div v-motion :initial="{ opacity: 0 }" :enter="{ opacity: 1, transition: { duration: 500, delay: 280 } }" class="flex items-center gap-3 text-xs dk-muted">
<span class="w-2 h-2 rounded-full bg-[#4ADE80] dk-pulse"></span>
<span><strong class="text-white">COSC</strong> · <strong class="text-white">Sceptix</strong> · <strong class="text-white">SOSC</strong></span>
</div>
</div>

<!--
Welcome everyone! Today we're sharing Hire Me. by DK24 — built by students from COSC, Sceptix, and SOSC for the Mangaluru–Udupi tech ecosystem.
-->

---
transition: slide-left
---

<DkChrome index="02" tag="The Spark" />

<div class="flex flex-col justify-center">
<h1 v-motion :initial="{ opacity: 0, y: 18 }" :enter="{ opacity: 1, y: 0, transition: { duration: 450 } }" class="text-4xl font-bold mb-6">
It started in<br />
<span class="dk-green">a community chat.</span>
</h1>
<div class="grid grid-cols-2 gap-5 mb-5">
<div v-click class="dk-card flex flex-col gap-2.5 py-4 px-5">
<div class="flex items-center justify-between text-xs">
<div class="flex items-center gap-2">
<img src="/deveesh.png" alt="Deveesh Shetty" class="w-6 h-6 rounded-full object-cover object-top border border-[#4ADE80]/40 shrink-0" />
<span class="font-semibold dk-green">Deveesh Shetty</span>
</div>
<span class="font-mono text-[11px] dk-muted">04/07 · 7:50 PM</span>
</div>
<p class="text-sm text-[#D6DFDA] leading-relaxed">
"We have another interesting project to build — a job portal and Hire Me platform. There is a need in the region for it."
</p>
</div>
<div v-click class="dk-card dk-card-accent flex flex-col gap-2.5 py-4 px-5">
<div class="flex items-center justify-between text-xs">
<div class="flex items-center gap-2">
<img src="/aditya.jpg" alt="Aditya Punja" class="w-6 h-6 rounded-full object-cover object-top border border-[#4ADE80]/40 shrink-0" />
<span class="font-semibold dk-green">Aditya Punja</span>
</div>
<span class="font-mono text-[11px] dk-muted">04/07 · 8:04 PM</span>
</div>
<p class="text-sm text-[#D6DFDA] leading-relaxed">
"Startups are already posting internship needs in our WhatsApp group — DK24 students are skilled and ready."
</p>
</div>
</div>
<div v-click class="flex items-center gap-2.5 text-xs dk-muted">
<lucide-arrow-right class="w-4 h-4 dk-green shrink-0" />
<span>Ship a real platform for <strong class="text-white">Mangaluru–Udupi</strong> that puts regional talent on the map for ecosystem players &amp; government.</span>
</div>
</div>

<!--
This didn't start as a slide deck idea — it started in our WhatsApp group back in July. Deveesh flagged the regional need, and Aditya pointed out that startups were already dropping internship requests in the group while DK24 students had the skills. Our job was to build it and prove what student builders in Mangaluru–Udupi can ship.
-->

---
transition: slide-left
---

<DkChrome index="03" tag="The Gap" />

<div class="flex flex-col justify-center">
<h1 v-motion :initial="{ opacity: 0, y: 18 }" :enter="{ opacity: 1, y: 0, transition: { duration: 450 } }" class="text-4xl font-bold mb-7">
Talent is here.<br />
<span class="dk-green">Discovery is broken.</span>
</h1>
<div class="grid grid-cols-2 gap-5">
<div v-click class="dk-card dk-card-accent flex flex-col gap-3.5 py-5">
<div class="flex items-center gap-2.5 text-sm font-semibold dk-green">
<lucide-code-2 class="w-4 h-4" />
<span>On Campus</span>
</div>
<ul class="space-y-3 text-base text-[#D6DFDA] list-none pl-0 m-0">
<li class="flex items-center gap-2.5">
<lucide-check class="w-4 h-4 dk-green shrink-0" />
<span>Real projects &amp; open source</span>
</li>
<li class="flex items-center gap-2.5">
<lucide-check class="w-4 h-4 dk-green shrink-0" />
<span>Hackathon winners</span>
</li>
<li class="flex items-center gap-2.5">
<lucide-check class="w-4 h-4 dk-green shrink-0" />
<span>Learning in public</span>
</li>
</ul>
</div>
<div v-click class="dk-card flex flex-col gap-3.5 py-5">
<div class="flex items-center gap-2.5 text-sm font-semibold text-white">
<lucide-unlink class="w-4 h-4 dk-muted" />
<span>In Hiring</span>
</div>
<ul class="space-y-3 text-base dk-muted list-none pl-0 m-0">
<li class="flex items-center gap-2.5">
<lucide-minus class="w-4 h-4 dk-muted shrink-0" />
<span>Internships buried in WhatsApp</span>
</li>
<li class="flex items-center gap-2.5">
<lucide-minus class="w-4 h-4 dk-muted shrink-0" />
<span>Resumes hide real code</span>
</li>
<li class="flex items-center gap-2.5">
<lucide-minus class="w-4 h-4 dk-muted shrink-0" />
<span>No trusted proof signal</span>
</li>
</ul>
</div>
</div>
</div>

<!--
Across coastal Karnataka, students are building real projects, winning hackathons, and learning in public outside the classroom. Yet startups nearby rarely hear about them, and generic job boards bury genuine builders under keyword resumes.
-->

---
transition: slide-left
---

<DkChrome index="04" tag="The Solution" />

<div class="flex flex-col justify-center">
<h1 v-motion :initial="{ opacity: 0, y: 18 }" :enter="{ opacity: 1, y: 0, transition: { duration: 450 } }" class="text-4xl font-bold mb-7">
Builders &amp; startups,<br />
<span class="dk-green">connected.</span>
</h1>
<div class="grid grid-cols-3 gap-4">
<div v-click class="dk-card flex flex-col justify-between gap-5 py-5">
<div>
<lucide-github class="w-5 h-5 dk-green mb-3" />
<h3 class="text-lg font-semibold text-white mb-1.5">Proof Over Paper</h3>
<p class="text-sm dk-muted">Projects, GitHub &amp; hackathon wins.</p>
</div>
<div class="text-[11px] font-mono dk-green">STUDENTS</div>
</div>
<div v-click class="dk-card dk-card-accent flex flex-col justify-between gap-5 py-5">
<div>
<lucide-badge-check class="w-5 h-5 dk-green mb-3" />
<h3 class="text-lg font-semibold text-white mb-1.5">DK24 Verified</h3>
<p class="text-sm text-[#D6DFDA]">Club-backed trust signal.</p>
</div>
<div class="text-[11px] font-mono dk-green">TRUST LAYER</div>
</div>
<div v-click class="dk-card flex flex-col justify-between gap-5 py-5">
<div>
<lucide-kanban class="w-5 h-5 dk-green mb-3" />
<h3 class="text-lg font-semibold text-white mb-1.5">Hiring Pipeline</h3>
<p class="text-sm dk-muted">Post roles &amp; track stages.</p>
</div>
<div class="text-[11px] font-mono dk-green">STARTUPS</div>
</div>
</div>
</div>

<!--
Hire Me bridges the gap with three pillars: proof of work front and center, a meaningful DK24 Verified community badge (since member clubs hold a high bar for entry), and a direct hiring pipeline for startups — from prototypes to full-time roles.
-->

---
transition: slide-left
---

<DkChrome index="05" tag="The Consortium" />

<div class="flex flex-col justify-center max-w-3xl">
<h1 v-motion :initial="{ opacity: 0, y: 18 }" :enter="{ opacity: 1, y: 0, transition: { duration: 450 } }" class="text-4xl font-bold mb-3">
The community<br />
<span class="dk-green">behind Hire Me.</span>
</h1>
<p v-motion :initial="{ opacity: 0, y: 12 }" :enter="{ opacity: 1, y: 0, transition: { duration: 450, delay: 90 } }" class="text-base dk-muted mb-6">
DK24 connects college tech communities across Mangaluru–Udupi.
</p>
<div v-motion :initial="{ opacity: 0, y: 16 }" :enter="{ opacity: 1, y: 0, transition: { duration: 480, delay: 160 } }" class="grid grid-cols-3 gap-4 mb-6">
<div class="dk-card dk-card-accent py-3.5 px-4 flex items-center gap-3.5">
<img src="/logos/cosc.jpg" alt="COSC" class="w-11 h-11 rounded-lg object-cover bg-white shrink-0" />
<div class="text-lg font-bold dk-green">COSC</div>
</div>
<div class="dk-card dk-card-accent py-3.5 px-4 flex items-center gap-3.5">
<img src="/logos/spectix.jpeg" alt="Sceptix" class="w-11 h-11 rounded-lg object-cover bg-[#e5e5e5] shrink-0" />
<div class="text-lg font-bold dk-green">Sceptix</div>
</div>
<div class="dk-card dk-card-accent py-3.5 px-4 flex items-center gap-3.5">
<img src="/logos/sosc.png" alt="SOSC" class="w-11 h-11 rounded-lg object-cover shrink-0" />
<div class="text-lg font-bold dk-green">SOSC</div>
</div>
</div>
<div v-motion :initial="{ opacity: 0 }" :enter="{ opacity: 1, transition: { duration: 450, delay: 250 } }" class="flex flex-wrap gap-2.5 text-xs">
<span class="dk-pill">Collaboration</span>
<span class="dk-pill">Learning in public</span>
<span class="dk-pill">Building real solutions</span>
</div>
</div>

<!--
Hire Me was built by students from COSC, Sceptix, and SOSC under DK24 — helping campuses share knowledge, collaborate across colleges, and build real solutions together.
-->

---
transition: slide-left
---

<DkChrome index="06" tag="How It Works" />

<div class="flex flex-col justify-center">
<h1 v-motion :initial="{ opacity: 0, y: 18 }" :enter="{ opacity: 1, y: 0, transition: { duration: 450 } }" class="text-4xl font-bold mb-7">
Sign-in to <span class="dk-green">opportunity.</span>
</h1>
<div class="grid grid-cols-4 gap-3.5">
<div v-click class="dk-card flex flex-col gap-3 py-5">
<div class="flex items-center justify-between">
<span class="dk-step-num">1</span>
<lucide-log-in class="w-4 h-4 dk-muted" />
</div>
<h3 class="text-base font-semibold text-white">Sign in</h3>
<p class="text-xs dk-muted">Google + choose role.</p>
</div>
<div v-click class="dk-card flex flex-col gap-3 py-5">
<div class="flex items-center justify-between">
<span class="dk-step-num">2</span>
<lucide-user-cog class="w-4 h-4 dk-muted" />
</div>
<h3 class="text-base font-semibold text-white">Profile</h3>
<p class="text-xs dk-muted">Skills, projects &amp; GitHub.</p>
</div>
<div v-click class="dk-card dk-card-accent flex flex-col gap-3 py-5">
<div class="flex items-center justify-between">
<span class="dk-step-num">3</span>
<lucide-shield-check class="w-4 h-4 dk-green" />
</div>
<h3 class="text-base font-semibold text-white">Verify</h3>
<p class="text-xs text-[#D6DFDA]">Submit USN for DK24.</p>
</div>
<div v-click class="dk-card flex flex-col gap-3 py-5">
<div class="flex items-center justify-between">
<span class="dk-step-num">4</span>
<lucide-rocket class="w-4 h-4 dk-muted" />
</div>
<h3 class="text-base font-semibold text-white">Apply or hire</h3>
<p class="text-xs dk-muted">Track every stage.</p>
</div>
</div>
</div>

<!--
From Google sign-in to role selection, profile setup with skills and projects, USN verification against DK24 club membership, and tracking applications or candidates — the entire flow lives in one place.
-->

---
transition: slide-left
---

<DkChrome index="07" tag="Verification" />

<div v-motion :initial="{ opacity: 0, y: 18 }" :enter="{ opacity: 1, y: 0, transition: { duration: 450 } }" class="mb-5">
<h1 class="text-3xl font-bold">
Verification that <span class="dk-green">means something.</span>
</h1>
</div>

```mermaid {scale: 0.94}
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#0E1C14', 'primaryTextColor': '#F3F5F4', 'primaryBorderColor': '#4ADE80', 'lineColor': '#4ADE80', 'secondaryColor': '#0B130F', 'tertiaryColor': '#0B130F', 'edgeLabelBackground': '#060A08', 'fontFamily': 'Plus Jakarta Sans, Inter, sans-serif' }}}%%
flowchart LR
  A["USN Submitted"] --> B{"Club Roster<br/>Match?"}
  B -- "Matched" --> C["DK24 Verified"]
  B -- "Unmatched" --> D["Admin Review"]
  D -- "Approved" --> C
  C --> E["Recruiter Trust"]
```

<div v-click class="grid grid-cols-3 gap-3 mt-6 text-xs">
<div class="dk-card py-2.5 px-3.5 flex items-center gap-2 text-white">
<lucide-check class="w-4 h-4 dk-green shrink-0" />
<span>USN submitted</span>
</div>
<div class="dk-card py-2.5 px-3.5 flex items-center gap-2 text-white">
<lucide-check class="w-4 h-4 dk-green shrink-0" />
<span>Matched to club roster</span>
</div>
<div class="dk-card dk-card-accent py-2.5 px-3.5 flex items-center gap-2 text-white">
<lucide-badge-check class="w-4 h-4 dk-green shrink-0" />
<span>DK24 Verified badge</span>
</div>
</div>

<!--
When a student submits their USN, it is matched directly against DK24 member club rosters. Unmatched requests route to an admin review queue, ensuring legitimate members get verified while preserving the badge's high bar.
-->

---
transition: slide-left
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
<h3 class="text-base font-semibold text-white">Show Your Work</h3>
<p class="text-xs dk-muted">Projects, GitHub &amp; hackathon wins.</p>
</div>
</div>
<div v-click class="dk-card flex items-center gap-3.5 py-5">
<lucide-sliders-horizontal class="w-5 h-5 dk-green shrink-0" />
<div>
<h3 class="text-base font-semibold text-white">Filter Roles</h3>
<p class="text-xs dk-muted">By role type &amp; work model.</p>
</div>
</div>
<div v-click class="dk-card flex items-center gap-3.5 py-5">
<lucide-activity class="w-5 h-5 dk-green shrink-0" />
<div>
<h3 class="text-base font-semibold text-white">Track Applications</h3>
<p class="text-xs dk-muted">Live pipeline stage at a glance.</p>
</div>
</div>
<div v-click class="dk-card flex items-center gap-3.5 py-5">
<lucide-bell class="w-5 h-5 dk-green shrink-0" />
<div>
<h3 class="text-base font-semibold text-white">Useful Updates</h3>
<p class="text-xs dk-muted">New roles &amp; status alerts.</p>
</div>
</div>
</div>
</div>

<!--
Students get a clean portfolio-style profile for their builds, filters by role type and work model, and real-time visibility into where every application stands.
-->

---
transition: slide-left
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
<span class="px-1.5 py-0.5 rounded bg-[#4ADE80]/15 dk-green text-[10px]">Accepted</span>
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
transition: slide-left
---

<DkChrome index="10" tag="FOSS & Ops" />

<div class="flex flex-col justify-center">
<h1 v-motion :initial="{ opacity: 0, y: 18 }" :enter="{ opacity: 1, y: 0, transition: { duration: 450 } }" class="text-4xl font-bold mb-7">
Open-source ethos,<br />
<span class="dk-green">community-run.</span>
</h1>
<div class="grid grid-cols-3 gap-4">
<div v-click class="dk-card flex flex-col gap-2.5 py-5">
<lucide-file-spreadsheet class="w-5 h-5 dk-green" />
<h3 class="text-base font-semibold text-white">CSV Roster Sync</h3>
<p class="text-xs dk-muted">Add members or bulk import via CSV.</p>
</div>
<div v-click class="dk-card flex flex-col gap-2.5 py-5">
<lucide-eye class="w-5 h-5 dk-green" />
<h3 class="text-base font-semibold text-white">Learning in Public</h3>
<p class="text-xs dk-muted">Shipped code over static resumes.</p>
</div>
<div v-click class="dk-card dk-card-accent flex flex-col gap-2.5 py-5">
<lucide-sprout class="w-5 h-5 dk-green" />
<h3 class="text-base font-semibold text-white">Coastal Flywheel</h3>
<p class="text-xs text-[#D6DFDA]">Local startups hire local builders.</p>
</div>
</div>
</div>

<!--
Club admins can add members individually or bulk import a CSV and review unmatched USN requests. Meanwhile, rewarding learning in public strengthens the regional open-source and startup ecosystem.
-->

---
transition: slide-left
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
transition: slide-left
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
transition: fade-out
---

<DkChrome index="13" tag="Q & A" />

<div class="flex flex-col justify-center max-w-3xl">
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
