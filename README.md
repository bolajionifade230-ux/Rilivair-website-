# Rilivair-website-
Rilivair™ is a smart wearable device for emergency asthma care. This website presents the product, explains its features, highlights market opportunity, and provides investor-friendly funding tiers. Built with HTML, Tailwind CSS, and JS, it is designed to be editable, visually appealing, and fully informative for potential investors and partners.
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Rilivair™ — When Seconds Matter, We Deliver</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@300;400;500;600;700;800&display=swap');
        
        :root {
            --primary: #0ea5e9;
            --secondary: #0369a1;
            --accent: #f43f5e;
            --dark: #0f172a;
        }

        body {
            font-family: 'Plus Jakarta Sans', sans-serif;
            scroll-behavior: smooth;
        }

        .hero-mesh {
            background-color: #ffffff;
            background-image: radial-gradient(at 0% 0%, rgba(14, 165, 233, 0.1) 0px, transparent 50%),
                              radial-gradient(at 100% 0%, rgba(244, 63, 94, 0.05) 0px, transparent 50%);
        }

        .comparison-card {
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
        }

        .comparison-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.1), 0 10px 10px -5px rgba(0, 0, 0, 0.04);
        }

        .btn-gradient {
            background: linear-gradient(135deg, #0ea5e9 0%, #0369a1 100%);
        }

        .glass-nav {
            background: rgba(255, 255, 255, 0.8);
            backdrop-filter: blur(10px);
            border-bottom: 1px solid rgba(226, 232, 240, 0.8);
        }

        .table-row-hover:hover {
            background-color: rgba(14, 165, 233, 0.03);
        }
    </style>
</head>
<body class="bg-slate-50 text-slate-900">

    <!-- Navigation -->
    <nav class="fixed w-full z-50 glass-nav">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between h-20 items-center">
                <div class="flex items-center space-x-2">
                    <div class="w-10 h-10 bg-sky-500 rounded-xl flex items-center justify-center text-white font-bold text-xl shadow-lg shadow-sky-200">R</div>
                    <span class="text-2xl font-800 tracking-tight text-slate-900 uppercase italic">Rilivair<span class="text-sky-500 font-bold">™</span></span>
                </div>
                <div class="hidden lg:flex space-x-8 items-center font-semibold text-slate-600">
                    <a href="#vision" class="hover:text-sky-500 transition">Our Vision</a>
                    <a href="#comparison" class="hover:text-sky-500 transition">Solution</a>
                    <a href="#funding" class="hover:text-sky-500 transition">Invest</a>
                    <a href="#contact" class="btn-gradient text-white px-6 py-2.5 rounded-full shadow-md hover:opacity-90 transition">Get Pitch Deck</a>
                </div>
            </div>
        </div>
    </nav>

    <!-- Hero Section -->
    <header class="relative pt-32 pb-20 md:pt-48 md:pb-40 hero-mesh">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
            <div class="max-w-4xl mx-auto">
                <h1 class="text-4xl md:text-6xl lg:text-7xl font-800 text-slate-900 mb-6 leading-[1.1]">
                    Reinventing Emergency Asthma Care — <span class="text-sky-500">Right on Your Wrist</span>
                </h1>
                <p class="text-lg md:text-xl text-slate-600 mb-10 leading-relaxed max-w-3xl mx-auto font-medium">
                    Rilivair™ is a smart wearable device that delivers life-saving asthma medication instantly, tracks usage, and connects patients to care — ensuring every second counts when lives are on the line.
                </p>
                <div class="flex flex-wrap justify-center gap-4">
                    <a href="#funding" class="btn-gradient text-white px-10 py-4 rounded-2xl font-bold text-lg shadow-xl hover:scale-105 transition-transform">Invest in Rilivair™</a>
                    <a href="#contact" class="bg-white text-slate-800 border-2 border-slate-100 px-10 py-4 rounded-2xl font-bold text-lg hover:bg-slate-50 transition shadow-sm">Join Early Access</a>
                </div>
            </div>
        </div>
    </header>

    <!-- Why Rilivair Section (Personal Story) -->
    <section id="vision" class="py-24 bg-white relative overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="bg-slate-900 rounded-[3rem] p-8 md:p-16 text-white relative">
                <div class="grid lg:grid-cols-2 gap-12 items-center">
                    <div>
                        <span class="text-sky-400 font-bold uppercase tracking-widest text-sm mb-4 block">The Genesis</span>
                        <h2 class="text-3xl md:text-4xl font-bold mb-6">Why Rilivair™ Was Created</h2>
                        <div class="space-y-6 text-slate-300 text-lg leading-relaxed">
                            <p>Every year, millions of asthma patients face life-threatening attacks, many in moments where help isn’t within reach. Conventional inhalers are effective but often inaccessible when panic strikes.</p>
                            <p class="border-l-4 border-sky-500 pl-6 italic">"I’ve personally witnessed patients struggle in emergencies — searching desperately for their inhaler while seconds slip away. Rilivair™ was created to bridge this gap."</p>
                            <p>Our mission is simple: To ensure medication is delivered immediately, reliably, and smartly, anywhere, anytime.</p>
                        </div>
                    </div>
                    <div class="bg-white/5 p-8 rounded-3xl backdrop-blur-sm border border-white/10">
                        <h3 class="text-xl font-bold mb-6 text-sky-400">The Core Insight</h3>
                        <div class="flex items-center gap-6">
                            <div class="text-5xl font-black text-rose-500">70%</div>
                            <p class="text-slate-400">of fatal attacks occur because medication wasn't reachable in time, not because it didn't exist.</p>
                        </div>
                        <div class="mt-8 pt-8 border-t border-white/10">
                            <p class="text-2xl font-bold text-white uppercase italic">"Accessibility — not availability — is the real killer."</p>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- The Problem (Comparison Table) -->
    <section id="comparison" class="py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center mb-16">
                <h2 class="text-3xl md:text-4xl font-bold text-slate-900 mb-4">Closing the Critical Gap</h2>
                <p class="text-slate-600">Asthma emergencies escalate in minutes. Conventional solutions leave gaps that Rilivair™ closes.</p>
            </div>

            <div class="overflow-x-auto shadow-2xl rounded-3xl border border-slate-200">
                <table class="w-full text-left bg-white border-collapse">
                    <thead>
                        <tr class="bg-slate-900 text-white">
                            <th class="p-6 font-bold uppercase tracking-wider text-sm">Problem Area</th>
                            <th class="p-6 font-bold uppercase tracking-wider text-sm">Conventional Inhalers</th>
                            <th class="p-6 font-bold uppercase tracking-wider text-sm bg-sky-600">Rilivair™ Solution</th>
                        </tr>
                    </thead>
                    <tbody class="divide-y divide-slate-100">
                        <tr class="table-row-hover">
                            <td class="p-6 font-bold text-slate-900">Accessibility</td>
                            <td class="p-6 text-slate-600">Must be carried; often misplaced</td>
                            <td class="p-6 font-semibold text-sky-600"><i class="fas fa-check-circle mr-2"></i>Always on wrist/arm</td>
                        </tr>
                        <tr class="table-row-hover">
                            <td class="p-6 font-bold text-slate-900">Panic Handling</td>
                            <td class="p-6 text-slate-600">High chance of incorrect use</td>
                            <td class="p-6 font-semibold text-sky-600"><i class="fas fa-check-circle mr-2"></i>Automatic delivery</td>
                        </tr>
                        <tr class="table-row-hover">
                            <td class="p-6 font-bold text-slate-900">Monitoring</td>
                            <td class="p-6 text-slate-600">No real-time tracking</td>
                            <td class="p-6 font-semibold text-sky-600"><i class="fas fa-check-circle mr-2"></i>App logs & alerts</td>
                        </tr>
                        <tr class="table-row-hover">
                            <td class="p-6 font-bold text-slate-900">Data Insights</td>
                            <td class="p-6 text-slate-600">None available</td>
                            <td class="p-6 font-semibold text-sky-600"><i class="fas fa-check-circle mr-2"></i>Smart dose analytics</td>
                        </tr>
                        <tr class="table-row-hover">
                            <td class="p-6 font-bold text-slate-900">Emergency Alerts</td>
                            <td class="p-6 text-slate-600">None</td>
                            <td class="p-6 font-semibold text-sky-600"><i class="fas fa-check-circle mr-2"></i>Auto-notify caregivers</td>
                        </tr>
                    </tbody>
                </table>
            </div>
        </div>
    </section>

    <!-- Product Variants Ecosystem -->
    <section class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center mb-16">
                <h2 class="text-3xl md:text-4xl font-bold mb-4">The Rilivair™ Ecosystem</h2>
                <p class="text-slate-600">A scalable range of devices to meet global demand across all segments.</p>
            </div>

            <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-6">
                <div class="comparison-card p-8 bg-slate-50 rounded-3xl border border-slate-100">
                    <h3 class="font-800 text-sky-600 mb-2">Core</h3>
                    <p class="text-xs font-bold text-slate-400 uppercase mb-4">Band Device</p>
                    <p class="text-sm text-slate-600 mb-6">Affordable, essential emergency wearable for mass-market accessibility.</p>
                    <div class="text-slate-900 font-bold text-xs uppercase tracking-widest">Target: Mass Market</div>
                </div>
                <div class="comparison-card p-8 bg-slate-50 rounded-3xl border border-slate-100">
                    <h3 class="font-800 text-sky-600 mb-2">Device+</h3>
                    <p class="text-xs font-bold text-slate-400 uppercase mb-4">Enhanced Unit</p>
                    <p class="text-sm text-slate-600 mb-6">Improved tracking, connectivity, and UI for active lifestyle users.</p>
                    <div class="text-slate-900 font-bold text-xs uppercase tracking-widest">Target: Active Users</div>
                </div>
                <div class="comparison-card p-8 bg-slate-50 rounded-3xl border border-slate-100">
                    <h3 class="font-800 text-sky-600 mb-2">Watch</h3>
                    <p class="text-xs font-bold text-slate-400 uppercase mb-4">Edition</p>
                    <p class="text-sm text-slate-600 mb-6">Integrated smartwatch style for the health-conscious premium segment.</p>
                    <div class="text-slate-900 font-bold text-xs uppercase tracking-widest">Target: Premium</div>
                </div>
                <div class="comparison-card p-8 bg-slate-900 rounded-3xl border border-sky-500/30">
                    <h3 class="font-800 text-sky-400 mb-2">Smart</h3>
                    <p class="text-xs font-bold text-slate-500 uppercase mb-4">Premium AI</p>
                    <p class="text-sm text-slate-400 mb-6">AI-driven predictive alerts and deep clinical monitoring insights.</p>
                    <div class="text-sky-400 font-bold text-xs uppercase tracking-widest">Target: Clinical</div>
                </div>
            </div>
        </div>
    </section>

    <!-- Funding Tiers -->
    <section id="funding" class="py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center mb-16">
                <h2 class="text-3xl md:text-4xl font-bold text-slate-900 mb-4">Funding & Investment</h2>
                <p class="text-slate-600">We are raising capital to build, test, and launch the Rilivair™ MVP.</p>
            </div>

            <div class="grid lg:grid-cols-4 gap-8 mb-16">
                <!-- Tier Item -->
                <div class="bg-white p-8 rounded-3xl shadow-sm border border-slate-200">
                    <h4 class="text-slate-400 font-bold text-xs uppercase tracking-widest mb-2">Supporter</h4>
                    <div class="text-2xl font-black text-slate-900 mb-6">$500 – $2k</div>
                    <ul class="text-sm text-slate-600 space-y-3">
                        <li class="flex items-start gap-2"><i class="fas fa-check text-sky-500 mt-1"></i> Early recognition</li>
                        <li class="flex items-start gap-2"><i class="fas fa-check text-sky-500 mt-1"></i> Exclusive updates</li>
                        <li class="flex items-start gap-2"><i class="fas fa-check text-sky-500 mt-1"></i> Early product access</li>
                    </ul>
                </div>
                <div class="bg-white p-8 rounded-3xl shadow-sm border border-slate-200">
                    <h4 class="text-slate-400 font-bold text-xs uppercase tracking-widest mb-2">Builder</h4>
                    <div class="text-2xl font-black text-slate-900 mb-6">$2k – $10k</div>
                    <ul class="text-sm text-slate-600 space-y-3">
                        <li class="flex items-start gap-2"><i class="fas fa-check text-sky-500 mt-1"></i> Behind-the-scenes access</li>
                        <li class="flex items-start gap-2"><i class="fas fa-check text-sky-500 mt-1"></i> Priority allocation</li>
                    </ul>
                </div>
                <div class="bg-sky-600 p-8 rounded-3xl shadow-xl text-white transform md:scale-105">
                    <h4 class="text-sky-200 font-bold text-xs uppercase tracking-widest mb-2">Strategic</h4>
                    <div class="text-2xl font-black mb-6">$10k – $50k</div>
                    <ul class="text-sm text-sky-50 space-y-3">
                        <li class="flex items-start gap-2"><i class="fas fa-check text-white mt-1"></i> Founding team access</li>
                        <li class="flex items-start gap-2"><i class="fas fa-check text-white mt-1"></i> Premium updates</li>
                        <li class="flex items-start gap-2"><i class="fas fa-star text-white mt-1"></i> Strategic influence</li>
                    </ul>
                </div>
                <div class="bg-white p-8 rounded-3xl shadow-sm border border-slate-200">
                    <h4 class="text-slate-400 font-bold text-xs uppercase tracking-widest mb-2">Lead</h4>
                    <div class="text-2xl font-black text-slate-900 mb-6">$50k+</div>
                    <ul class="text-sm text-slate-600 space-y-3">
                        <li class="flex items-start gap-2"><i class="fas fa-check text-sky-500 mt-1"></i> Advisory influence</li>
                        <li class="flex items-start gap-2"><i class="fas fa-check text-sky-500 mt-1"></i> High-impact participation</li>
                    </ul>
                </div>
            </div>

            <div class="p-8 bg-slate-900 rounded-[2rem] text-center">
                <p class="text-slate-400 text-sm max-w-2xl mx-auto">
                    Note: Equity is structured carefully at the appropriate stage; early investors benefit from access, influence, and product tier advantages.
                </p>
            </div>
        </div>
    </section>

    <!-- Meet the Innovator -->
    <section class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid lg:grid-cols-2 gap-16 items-center">
                <div class="order-2 lg:order-1">
                    <span class="text-sky-600 font-bold uppercase tracking-widest text-sm mb-4 block">Meet the Innovator</span>
                    <h2 class="text-3xl md:text-5xl font-black text-slate-900 mb-6">Onifade Bolaji Adewale (OBA)</h2>
                    <p class="text-lg text-slate-600 mb-8 italic">"My mission with Rilivair™ is to ensure no life is lost due to inaccessibility of care."</p>
                    
                    <div class="grid sm:grid-cols-2 gap-4">
                        <div class="p-4 bg-slate-50 rounded-2xl flex items-center gap-4">
                            <div class="w-10 h-10 bg-white rounded-lg flex items-center justify-center text-sky-600 shadow-sm"><i class="fas fa-mortar-pestle"></i></div>
                            <span class="font-semibold text-sm">Pharmacy Expertise</span>
                        </div>
                        <div class="p-4 bg-slate-50 rounded-2xl flex items-center gap-4">
                            <div class="w-10 h-10 bg-white rounded-lg flex items-center justify-center text-sky-600 shadow-sm"><i class="fas fa-rocket"></i></div>
                            <span class="font-semibold text-sm">Health Tech Strategy</span>
                        </div>
                        <div class="p-4 bg-slate-50 rounded-2xl flex items-center gap-4">
                            <div class="w-10 h-10 bg-white rounded-lg flex items-center justify-center text-sky-600 shadow-sm"><i class="fas fa-cogs"></i></div>
                            <span class="font-semibold text-sm">Startup Execution</span>
                        </div>
                        <div class="p-4 bg-slate-50 rounded-2xl flex items-center gap-4">
                            <div class="w-10 h-10 bg-white rounded-lg flex items-center justify-center text-sky-600 shadow-sm"><i class="fas fa-globe"></i></div>
                            <span class="font-semibold text-sm">Global Healthcare Vision</span>
                        </div>
                    </div>
                </div>
                <div class="order-1 lg:order-2 flex justify-center">
                    <div class="relative">
                        <div class="w-72 h-72 md:w-96 md:h-96 bg-sky-100 rounded-[3rem] overflow-hidden rotate-3"></div>
                        <div class="absolute inset-0 w-72 h-72 md:w-96 md:h-96 bg-slate-200 rounded-[3rem] flex items-center justify-center -rotate-3 border-4 border-white shadow-xl">
                            <i class="fas fa-user-tie text-9xl text-slate-400"></i>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Call to Action -->
    <section id="contact" class="py-24 bg-slate-900 text-white relative overflow-hidden">
        <div class="max-w-4xl mx-auto px-4 text-center relative z-10">
            <h2 class="text-3xl md:text-5xl font-bold mb-8">Join the Movement</h2>
            <p class="text-xl text-slate-400 mb-12">Building a future where no one loses their life because help wasn’t within reach.</p>
            
            <div class="flex flex-wrap justify-center gap-6 mb-16">
                <a href="mailto:rilivair@gmail.com" class="btn-gradient px-8 py-4 rounded-2xl font-bold text-lg">Invest Now</a>
                <a href="tel:+234810312802" class="bg-white/10 hover:bg-white/20 px-8 py-4 rounded-2xl font-bold text-lg transition">Partner With Us</a>
            </div>

            <div class="grid sm:grid-cols-2 gap-8 text-left border-t border-white/10 pt-12">
                <div>
                    <h4 class="text-sky-400 font-bold uppercase text-xs mb-4">Direct Contact</h4>
                    <p class="text-xl font-bold mb-1 italic">rilivair@gmail.com</p>
                    <p class="text-slate-400">+234 810 312 802</p>
                </div>
                <div class="text-right sm:text-left">
                    <h4 class="text-sky-400 font-bold uppercase text-xs mb-4">Investor Inquiries</h4>
                    <p class="text-slate-400">Request the Full Proposal and Financial Roadmap</p>
                </div>
            </div>
        </div>
        <div class="absolute top-0 right-0 w-[500px] h-[500px] bg-sky-500/10 blur-[120px] rounded-full"></div>
    </section>

    <!-- Footer -->
    <footer class="bg-slate-950 text-slate-500 py-12 border-t border-slate-900">
        <div class="max-w-7xl mx-auto px-4 text-center">
            <p class="text-xs mb-6 max-w-2xl mx-auto leading-relaxed">
                Rilivair™ is currently in development. All projections, features, and regulatory pathways are subject to refinement during technical development and clinical review.
            </p>
            <div class="flex items-center justify-center space-x-2 mb-6">
                <div class="w-6 h-6 bg-sky-500/20 text-sky-500 rounded flex items-center justify-center font-bold text-[10px]">R</div>
                <span class="text-sm font-bold text-slate-300">RILIVAIR™ HEALTHCARE</span>
            </div>
            <p class="text-[10px] uppercase tracking-widest">&copy; 2024 Rilivair™ Innovations. All rights reserved.</p>
        </div>
    </footer>

    <script>
        // Smooth scroll
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                document.querySelector(this.getAttribute('href')).scrollIntoView({
                    behavior: 'smooth'
                });
            });
        });

        // Simple scroll reveal for the nav
        window.addEventListener('scroll', () => {
            const nav = document.querySelector('nav');
            if (window.scrollY > 100) {
                nav.classList.add('py-2');
                nav.querySelector('div').classList.remove('h-20');
                nav.querySelector('div').classList.add('h-16');
            } else {
                nav.classList.remove('py-2');
                nav.querySelector('div').classList.add('h-20');
                nav.querySelector('div').classList.remove('h-16');
            }
        });
    </script>
</body>
</html>
