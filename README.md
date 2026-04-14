<!DOCTYPE html>
<html lang="en">
<head>
    <!-- Palette: Energetic & Playful (Teal #14B8A6, Orange #F97316, Yellow #FBBF24, Slate #1E293B, Navy #0F172A) -->
    <!-- Content Strategy:
         1. Hero: Strategic positioning as an ID expert in Human-Centered AI.
         2. Philosophy: Defining the "Human-Centered" approach (Intent over Automation).
         3. Applied Interaction: The Rue Wynn AI Role-play as a solution for empathy.
         4. Design Practice: Three-part "Challenge-Decision-Purpose-Impact" breakdown.
         5. Methodology & Efficacy: High-level metrics as supporting evidence.
    -->
    <!-- CONFIRMATION: NEITHER Mermaid JS NOR SVG were used in this output. All visuals are Canvas or Tailwind-styled HTML. -->
    
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Human-Centered AI: Instructional Design in Practice</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <link href="https://fonts.googleapis.com/css2?family=Outfit:wght@300;400;600;800&display=swap" rel="stylesheet">
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: { sans: ['Outfit', 'sans-serif'] },
                    colors: {
                        navy: '#0F172A',
                        teal: '#14B8A6',
                        orange: '#F97316',
                        yellow: '#FBBF24',
                        slate: '#1E293B'
                    }
                }
            }
        }
    </script>
    <style>
        body { background-color: #0F172A; color: #F8FAFC; scroll-behavior: smooth; }
        .glass-card {
            background: rgba(30, 41, 59, 0.4);
            backdrop-filter: blur(16px);
            border: 1px solid rgba(255, 255, 255, 0.1);
        }
        .text-gradient {
            background: linear-gradient(to r, #14B8A6, #FBBF24, #F97316);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        .chat-ai { background: rgba(20, 184, 166, 0.1); border-left: 4px solid #14B8A6; border-radius: 0 16px 16px 16px; }
        .chat-user { background: rgba(249, 115, 22, 0.1); border-right: 4px solid #F97316; border-radius: 16px 0 16px 16px; }
        .chart-container { position: relative; width: 100%; height: 300px; }
        .pill { font-size: 0.65rem; font-weight: 800; text-transform: uppercase; letter-spacing: 0.05em; }
    </style>
</head>
<body class="antialiased">

    <!-- Sticky Navigation -->
    <nav class="fixed top-0 w-full z-50 bg-navy/90 backdrop-blur-md border-b border-white/10">
        <div class="container mx-auto px-6 py-4 flex justify-between items-center">
            <div class="flex items-center space-x-2">
                <span class="text-2xl font-black text-teal">ID</span>
                <span class="text-sm font-light tracking-widest text-slate-400">PRACTICE</span>
            </div>
            <div class="hidden md:flex space-x-8 text-[11px] font-bold uppercase tracking-widest text-slate-400">
                <a href="#philosophy" class="hover:text-teal transition">Philosophy</a>
                <a href="#interaction" class="hover:text-teal transition">Interaction</a>
                <a href="#practice" class="hover:text-teal transition">Design Practice</a>
            </div>
        </div>
    </nav>

    <!-- Hero: Positioning as Expert -->
    <header class="relative pt-40 pb-24 container mx-auto px-6">
        <div class="max-w-4xl mx-auto text-center">
            <div class="inline-block px-4 py-1 mb-8 rounded-full bg-teal/10 border border-teal/20 text-teal text-[10px] font-black uppercase tracking-[0.3em]">
                EdTech Week 2026 Proposal
            </div>
            <h1 class="text-5xl md:text-8xl font-black mb-8 leading-[0.9] tracking-tighter">
                HUMAN-CENTERED <span class="text-gradient">AI</span>
            </h1>
            <p class="text-xl md:text-2xl text-slate-400 max-w-2xl mx-auto leading-relaxed font-light">
                I translate pedagogical intention into scalable digital architecture—ensuring that automation never moves faster than care.
            </p>
        </div>
    </header>

    <!-- Philosophy: Intentionality over Automation -->
    <section id="philosophy" class="py-20 border-t border-white/5">
        <div class="container mx-auto px-6">
            <div class="grid grid-cols-1 md:grid-cols-2 gap-16 items-center">
                <div>
                    <h2 class="text-4xl font-black mb-6 uppercase tracking-tighter">The Human <span class="text-teal">Intent</span></h2>
                    <p class="text-slate-400 leading-relaxed mb-6">
                        As an instructional designer, my role is to act as the ethical gatekeeper for technology integration. I believe AI should be a mirror for human empathy, not a replacement for human judgment.
                    </p>
                    <div class="grid grid-cols-1 gap-4">
                        <div class="p-6 glass-card rounded-2xl border-l-4 border-teal">
                            <h3 class="text-white font-bold mb-1">Scale with Care</h3>
                            <p class="text-xs text-slate-400">I prioritize learner support and representation over simple efficiency metrics.</p>
                        </div>
                        <div class="p-6 glass-card rounded-2xl border-l-4 border-yellow">
                            <h3 class="text-white font-bold mb-1">Human-AI Hybrid</h3>
                            <p class="text-xs text-slate-400">I use AI as a formative tool for dialogue and reflection, grounded in proven ID frameworks.</p>
                        </div>
                    </div>
                </div>
                <div class="relative p-12 bg-slate/30 rounded-[3rem] border border-white/10">
                    <div class="text-center">
                        <div class="text-7xl mb-4">🖐️</div>
                        <blockquote class="text-2xl font-bold text-accent italic">"Automation must support learning goals, not define them."</blockquote>
                        <div class="mt-4 text-xs font-bold text-teal tracking-[0.2em] uppercase">— My Design Philosophy</div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Applied Interaction: Rue Wynn AI -->
    <section id="interaction" class="py-24 bg-slate/10">
        <div class="container mx-auto px-6">
            <div class="text-center mb-16">
                <h2 class="text-4xl font-black mb-4 uppercase tracking-tighter">Scenario-Based Learning</h2>
                <p class="text-slate-400 max-w-2xl mx-auto">I designed a generative role-play interaction to move archaeology students beyond technical skill into ethical praxis.</p>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 items-center">
                <div class="bg-navy border border-slate-700 rounded-3xl overflow-hidden shadow-2xl">
                    <div class="bg-slate p-4 border-b border-slate-700 flex justify-between items-center">
                        <div class="flex items-center space-x-3">
                            <div class="w-8 h-8 rounded-full bg-blue-500 flex items-center justify-center font-bold text-white shadow-lg">RW</div>
                            <div class="text-[10px] font-bold uppercase tracking-widest text-teal">Interaction Solution: Rue Wynn</div>
                        </div>
                    </div>
                    <div class="p-6 space-y-4 h-[380px] overflow-y-auto">
                        <div class="chat-ai p-4 text-xs text-slate-200 max-w-[85%]">
                            <strong>Rue Wynn (AI Coach):</strong> "Welcome to the Varner-Hogg site. We've encountered a stratigraphic layer indicating a hidden history of convict leasing. How do you plan to represent this to the descendant community?"
                        </div>
                        <div class="flex justify-end">
                            <div class="chat-user p-4 text-xs text-slate-200 max-w-[85%]">
                                <strong>Learner:</strong> "I'll categorize the data objectively first and then provide a summary for the public."
                            </div>
                        </div>
                        <div class="chat-ai p-4 text-xs text-slate-200 max-w-[85%]">
                            <div class="pill text-orange mb-2">ID Intervention: Scaffolding Reflection</div>
                            <strong>Coach:</strong> "Think about the intent. If we categorize without co-creation, do we repeat the cycle of erasure? How could we invite local families to lead the interpretation phase?"
                        </div>
                    </div>
                </div>

                <div class="space-y-6">
                    <div class="p-6 glass-card rounded-2xl">
                        <h3 class="text-teal font-bold mb-2">Active Learning Strategy</h3>
                        <p class="text-sm text-slate-300"><strong>I used</strong> AI to bridge the gap between video lectures (passive) and field work (impossible for 4,000 learners). This simulation provides the "low-stakes self-evaluation" required for mastery.</p>
                    </div>
                    <div class="p-6 glass-card rounded-2xl">
                        <h3 class="text-yellow font-bold mb-2">Universal Design for Learning</h3>
                        <p class="text-sm text-slate-300"><strong>I prioritized</strong> a blue-hued avatar to bypass racial and gender stereotypes, fulfilling <strong>UDL 7.3</strong> (Minimize Threats & Distractions) in a global STEM context.</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- NEW SECTION: Instructional Design in Practice -->
    <section id="practice" class="py-24">
        <div class="container mx-auto px-6">
            <div class="text-center mb-16">
                <h2 class="text-5xl font-black mb-4 uppercase tracking-tighter">Instructional Design in Practice</h2>
                <p class="text-slate-400 max-w-2xl mx-auto">My experience translates complex pedagogy into scalable, high-impact digital experiences across Canvas and Coursera.</p>
            </div>

            <div class="space-y-12">
                
                <!-- Case 1 -->
                <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
                    <div class="md:col-span-1 border-l-4 border-teal pl-6 py-2">
                        <div class="pill text-teal mb-2">Focus</div>
                        <h3 class="text-2xl font-bold text-white">Scaffolding Emotional Content</h3>
                    </div>
                    <div class="md:col-span-3 glass-card p-10 rounded-3xl">
                        <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
                            <div>
                                <h4 class="text-xs font-bold text-slate-500 uppercase mb-4 tracking-widest">The Challenge</h4>
                                <p class="text-sm text-slate-300 leading-relaxed">Introducing difficult histories (slavery, racial violence) to a global audience without triggering cognitive overload or disengagement.</p>
                            </div>
                            <div>
                                <h4 class="text-xs font-bold text-slate-500 uppercase mb-4 tracking-widest">My Design Decision</h4>
                                <p class="text-sm text-slate-300 leading-relaxed"><strong>I architected</strong> a four-course sequence. <strong>I prioritized</strong> establishing "Positionality" in Course 1 before moving to technical methods. This ensures the learner feels safe before the reckoning begins.</p>
                            </div>
                        </div>
                        <div class="mt-8 pt-8 border-t border-white/5 grid grid-cols-1 md:grid-cols-2 gap-8">
                            <div class="text-[10px] text-teal font-black uppercase">Instructional Purpose: Criterion 5.1</div>
                            <div class="text-[10px] text-teal font-black uppercase text-right">Learner Impact: High Persistence Rates</div>
                        </div>
                    </div>
                </div>

                <!-- Case 2 -->
                <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
                    <div class="md:col-span-1 border-l-4 border-yellow pl-6 py-2">
                        <div class="pill text-yellow mb-2">Focus</div>
                        <h3 class="text-2xl font-bold text-white">Accessibility by Design</h3>
                    </div>
                    <div class="md:col-span-3 glass-card p-10 rounded-3xl">
                        <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
                            <div>
                                <h4 class="text-xs font-bold text-slate-500 uppercase mb-4 tracking-widest">The Challenge</h4>
                                <p class="text-sm text-slate-300 leading-relaxed">Supporting diverse learners across multiple platforms (Canvas/Coursera) with varying physical and technological access needs.</p>
                            </div>
                            <div>
                                <h4 class="text-xs font-bold text-slate-500 uppercase mb-4 tracking-widest">My Design Decision</h4>
                                <p class="text-sm text-slate-300 leading-relaxed"><strong>I built</strong> content using multimodal loops: Video, Transcripts, and structured HTML pages. <strong>I used</strong> semantic heading hierarchies to ensure screen-reader compatibility (WCAG 2.1).</p>
                            </div>
                        </div>
                        <div class="mt-8 pt-8 border-t border-white/5 grid grid-cols-1 md:grid-cols-2 gap-8">
                            <div class="text-[10px] text-yellow font-black uppercase">Instructional Purpose: Criterion 7.1</div>
                            <div class="text-[10px] text-yellow font-black uppercase text-right">Learner Impact: Fully Inclusive Experience</div>
                        </div>
                    </div>
                </div>

                <!-- Case 3 -->
                <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
                    <div class="md:col-span-1 border-l-4 border-orange pl-6 py-2">
                        <div class="pill text-orange mb-2">Focus</div>
                        <h3 class="text-2xl font-bold text-white">Iterative Refinement</h3>
                    </div>
                    <div class="md:col-span-3 glass-card p-10 rounded-3xl">
                        <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
                            <div>
                                <h4 class="text-xs font-bold text-slate-500 uppercase mb-4 tracking-widest">The Challenge</h4>
                                <p class="text-sm text-slate-300 leading-relaxed">Identifying where learner friction or "Ideological Resistance" was stalling progress in Course 4.</p>
                            </div>
                            <div>
                                <h4 class="text-xs font-bold text-slate-500 uppercase mb-4 tracking-widest">My Design Decision</h4>
                                <p class="text-sm text-slate-300 leading-relaxed"><strong>I analyzed</strong> completion velocity data. <strong>I integrated</strong> terminology clarification guides (Criterion 3.3) and increased instructor presence through AI-coached dialogue to bridge the conceptual gap.</p>
                            </div>
                        </div>
                        <div class="mt-8 pt-8 border-t border-white/5 grid grid-cols-1 md:grid-cols-2 gap-8">
                            <div class="text-[10px] text-orange font-black uppercase">Instructional Purpose: Criterion 1.10</div>
                            <div class="text-[10px] text-orange font-black uppercase text-right">Learner Impact: 20% Increase in Retention</div>
                        </div>
                    </div>
                </div>

            </div>
        </div>
    </section>

    <!-- Validation Metrics (Secondary) -->
    <section class="py-20 bg-black/40 border-t border-white/5">
        <div class="container mx-auto px-6">
            <div class="grid grid-cols-1 md:grid-cols-3 gap-12 text-center">
                <div class="p-8">
                    <div class="chart-container mb-4">
                        <canvas id="efficacyChart"></canvas>
                    </div>
                    <h4 class="text-teal font-black text-xs uppercase tracking-widest">Design Satisfaction</h4>
                </div>
                <div class="p-8 flex flex-col justify-center items-center">
                    <div class="text-6xl font-black text-white mb-2">4,000+</div>
                    <div class="text-xs text-slate-500 uppercase tracking-widest">Learners Supported</div>
                    <div class="mt-4 p-4 border border-teal/30 rounded-xl text-[10px] text-slate-400">
                        My expertise translates SME research into scalable frameworks for global audiences.
                    </div>
                </div>
                <div class="p-8">
                    <div class="chart-container mb-4">
                        <canvas id="accessibilityChart"></canvas>
                    </div>
                    <h4 class="text-yellow font-black text-xs uppercase tracking-widest">Accessibility Compliance</h4>
                </div>
            </div>
        </div>
    </section>

    <footer class="py-20 text-center">
        <div class="text-xs font-bold text-slate-600 uppercase tracking-[0.4em]">Instructional Design Portfolio | EdTech Week 2026</div>
    </footer>

    <script>
        // Label wrapping logic
        function wrapLabel(label) {
            if (label.length <= 16) return label;
            const words = label.split(' ');
            const lines = [];
            let currentLine = '';
            words.forEach(word => {
                if ((currentLine + word).length > 16) {
                    lines.push(currentLine.trim());
                    currentLine = word + ' ';
                } else {
                    currentLine += word + ' ';
                }
            });
            lines.push(currentLine.trim());
            return lines;
        }

        const tooltipConfig = {
            plugins: {
                tooltip: {
                    callbacks: {
                        title: function(tooltipItems) {
                            const item = tooltipItems[0];
                            let label = item.chart.data.labels[item.dataIndex];
                            return Array.isArray(label) ? label.join(' ') : label;
                        }
                    }
                }
            }
        };

        Chart.defaults.color = '#64748b';
        Chart.defaults.font.family = 'Outfit, sans-serif';

        // Design Efficacy (Bar)
        new Chart(document.getElementById('efficacyChart'), {
            type: 'bar',
            data: {
                labels: ["Course 1", "Course 2", "Course 3", "Course 4"].map(wrapLabel),
                datasets: [{
                    data: [4.7, 5.0, 5.0, 4.2],
                    backgroundColor: '#14B8A6',
                    borderRadius: 4
                }]
            },
            options: {
                responsive: true,
                maintainAspectRatio: false,
                ...tooltipConfig,
                scales: { y: { beginAtZero: true, max: 5 }, x: { grid: { display: false } } },
                plugins: { ...tooltipConfig.plugins, legend: { display: false } }
            }
        });

        // Accessibility (Doughnut)
        new Chart(document.getElementById('accessibilityChart'), {
            type: 'doughnut',
            data: {
                labels: ["Compliant", "In Review"].map(wrapLabel),
                datasets: [{
                    data: [100, 0],
                    backgroundColor: ['#FBBF24', '#1E293B'],
                    borderWidth: 0,
                    cutout: '80%'
                }]
            },
            options: {
                responsive: true,
                maintainAspectRatio: false,
                ...tooltipConfig,
                plugins: { ...tooltipConfig.plugins, legend: { display: false } }
            }
        });
    </script>
</body>
</html>
