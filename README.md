<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Jens-Peter Jungclaussen | Product Designer & Innovation Leader</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
            line-height: 1.6;
            color: #1a1a1a;
            background: #ffffff;
        }

        .hero {
            height: 100vh;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            text-align: center;
            position: relative;
            overflow: hidden;
        }

        .hero::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: 
                radial-gradient(circle at 20% 30%, rgba(255,255,255,0.15) 0%, transparent 40%),
                radial-gradient(circle at 80% 70%, rgba(255,255,255,0.1) 0%, transparent 40%);
        }

        .hero-content {
            position: relative;
            z-index: 1;
            max-width: 900px;
            padding: 2rem;
            animation: fadeInUp 1s ease-out;
        }

        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .hero h1 {
            font-size: 4rem;
            font-weight: 700;
            margin-bottom: 1rem;
            letter-spacing: -2px;
        }

        .hero p {
            font-size: 1.5rem;
            opacity: 0.9;
            margin-bottom: 2rem;
        }

        .cta-button {
            display: inline-block;
            padding: 1rem 2.5rem;
            background: white;
            color: #667eea;
            text-decoration: none;
            border-radius: 50px;
            font-weight: 600;
            transition: transform 0.3s ease, box-shadow 0.3s ease;
            box-shadow: 0 4px 15px rgba(0,0,0,0.2);
        }

        .cta-button:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(0,0,0,0.3);
        }

        .section {
            padding: 5rem 2rem;
            max-width: 1400px;
            margin: 0 auto;
        }

        .section-title {
            font-size: 2.5rem;
            margin-bottom: 3rem;
            text-align: center;
            position: relative;
            padding-bottom: 1rem;
        }

        .section-title::after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 50%;
            transform: translateX(-50%);
            width: 80px;
            height: 4px;
            background: linear-gradient(90deg, #667eea, #764ba2);
            border-radius: 2px;
        }

        .projects-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(380px, 1fr));
            gap: 3rem;
            margin-top: 3rem;
        }

        .project-card {
            background: white;
            border-radius: 20px;
            overflow: hidden;
            box-shadow: 0 4px 30px rgba(0,0,0,0.1);
            transition: transform 0.3s ease, box-shadow 0.3s ease;
            cursor: pointer;
        }

        .project-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 20px 60px rgba(0,0,0,0.2);
        }

        .project-card:hover .project-image {
            transform: scale(1.02);
        }

        .project-image {
            width: 100%;
            height: 280px;
            overflow: hidden;
            position: relative;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 5rem;
            color: rgba(255,255,255,0.9);
            transition: transform 0.5s ease;
        }

        .project-image.bg-1 {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
        }
        
        .project-image.bg-2 {
            background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
        }
        
        .project-image.bg-3 {
            background: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%);
        }
        
        .project-image.bg-4 {
            background: linear-gradient(135deg, #43e97b 0%, #38f9d7 100%);
        }
        
        .project-image.bg-5 {
            background: linear-gradient(135deg, #fa709a 0%, #fee140 100%);
        }
        
        .project-image.bg-6 {
            background: linear-gradient(135deg, #30cfd0 0%, #330867 100%);
        }
        
        .project-image.bg-7 {
            background: linear-gradient(135deg, #a8edea 0%, #fed6e3 100%);
        }
        
        .project-image.bg-8 {
            background: linear-gradient(135deg, #ff9a9e 0%, #fecfef 100%);
        }
        
        .project-image.bg-9 {
            background: linear-gradient(135deg, #ffecd2 0%, #fcb69f 100%);
        }
        
        .project-image.bg-10 {
            background: linear-gradient(135deg, #ff6e7f 0%, #bfe9ff 100%);
        }

        .project-image img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.5s ease;
        }

        .project-badge {
            position: absolute;
            top: 1rem;
            right: 1rem;
            background: rgba(255,255,255,0.95);
            padding: 0.5rem 1rem;
            border-radius: 20px;
            font-size: 0.85rem;
            font-weight: 600;
            color: #667eea;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }

        .project-content {
            padding: 2rem;
        }

        .project-title {
            font-size: 1.6rem;
            font-weight: 700;
            margin-bottom: 0.5rem;
            color: #1a1a1a;
        }

        .project-category {
            font-size: 0.85rem;
            color: #667eea;
            font-weight: 600;
            text-transform: uppercase;
            letter-spacing: 1px;
            margin-bottom: 1rem;
        }

        .project-description {
            color: #555;
            line-height: 1.8;
            font-size: 0.98rem;
            margin-bottom: 1rem;
        }

        .project-highlights {
            list-style: none;
            margin-top: 1rem;
            padding-top: 1rem;
            border-top: 1px solid #eee;
        }

        .project-highlights li {
            padding: 0.4rem 0;
            color: #666;
            font-size: 0.9rem;
            position: relative;
            padding-left: 1.5rem;
        }

        .project-highlights li::before {
            content: '→';
            position: absolute;
            left: 0;
            color: #667eea;
            font-weight: bold;
        }

        .about-section {
            background: #f8f9fa;
        }

        .about-content {
            max-width: 800px;
            margin: 0 auto;
            text-align: center;
            font-size: 1.1rem;
            line-height: 1.9;
            color: #444;
        }

        .contact-section {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            text-align: center;
        }

        .contact-links {
            display: flex;
            justify-content: center;
            gap: 2rem;
            margin-top: 2rem;
            flex-wrap: wrap;
        }

        .contact-link {
            color: white;
            text-decoration: none;
            font-size: 1.1rem;
            padding: 0.8rem 2rem;
            border: 2px solid white;
            border-radius: 50px;
            transition: all 0.3s ease;
        }

        .contact-link:hover {
            background: white;
            color: #667eea;
            transform: translateY(-2px);
        }

        .featured-card {
            grid-column: span 2;
        }

        @media (max-width: 1200px) {
            .featured-card {
                grid-column: span 1;
            }
        }

        @media (max-width: 768px) {
            .hero h1 {
                font-size: 2.5rem;
            }
            .hero p {
                font-size: 1.2rem;
            }
            .projects-grid {
                grid-template-columns: 1fr;
            }
            .featured-card {
                grid-column: span 1;
            }
        }
    </style>
</head>
<body>
    <section class="hero">
        <div class="hero-content">
            <h1>Jens-Peter Jungclaussen</h1>
            <p>Product Designer & Innovation Leader</p>
            <p style="font-size: 1.2rem; opacity: 0.8;">Inventing new paradigms at the intersection of design, technology & human experience</p>
            <a href="#work" class="cta-button">View My Work</a>
        </div>
    </section>

    <section class="section about-section">
        <h2 class="section-title">About</h2>
        <div class="about-content">
            <p>I'm a product designer and inventor who builds experiences that don't exist yet. From pioneering Computer Vision + AR interfaces at Brightday to designing transit systems serving millions at SFMTA and Caltrain, I thrive at the frontier where innovative technology meets human-centered design. My work spans startups, large-scale civic projects, and physical inventions—always asking "what if?" and then building the answer.</p>
        </div>
    </section>

    <section id="work" class="section">
        <h2 class="section-title">Selected Work</h2>
        <div class="projects-grid">
            
            <div class="project-card featured-card" onclick="window.open('https://www.brightday.com', '_blank')">
                <div class="project-image">
                    <img src="https://images.squarespace-cdn.com/content/v1/59b9f632d55b416f121dab8d/1641934648612-GRMAD3Z70V748MYDPTYS/Messages+Image%283347730193%29.jpeg?format=2500w" alt="Description">
                    <div class="project-badge">Featured</div>
                </div>
                <div class="project-content">
                    <div class="project-category">AI + Computer Vision + AR</div>
                    <h3 class="project-title">Brightday</h3>
                    <p class="project-description">Co-founded and led product design for the first-ever AI-powered posture correction platform. Created entirely new interaction paradigm using Computer Vision and Augmented Reality for real-time movement feedback—no wearables, sensors, or equipment required. Just your computer's camera.</p>
                    <ul class="project-highlights">
                        <li>Pioneered CV/AR interface for health and wellness</li>
                        <li>Led end-to-end user research and usability testing</li>
                        <li>Designed intuitive real-time feedback system</li>
                        <li>Built product from 0 / working on acquisition</li>
                        <li>Deployed by Airbnb, Cruise, and other organizations</li>
                    </ul>
                </div>
            </div>

            <div class="project-card" onclick="window.open('https://www.forshore.surf', '_blank')">
                <div class="project-image bg-2">
                    <img src="https://static.wixstatic.com/media/a36029_88b7a1ab4adc417b92f253988023a29e~mv2.jpeg/v1/fill/w_1179,h_1190,al_c,q_85,enc_avif,quality_auto/a36029_88b7a1ab4adc417b92f253988023a29e~mv2.jpeg
" alt="Description">
                    <div class="project-badge">🏄 Active</div>
                </div>
                <div class="project-content">
                    <div class="project-category">Product Design + Sports Innovation</div>
                    <h3 class="project-title">ForShore</h3>
                    <p class="project-description">Patented, Invented and designed revolutionary surf training machine that allows training take offs and bottom turns. Combining mechanical innovation with body position awareness technology to help surfers train anytime, anywhere.</p>
                    <ul class="project-highlights">
                        <li>Installations in Maui, Huntington Beach, Germany</li>
                        <li>Invited to Kelly Slater Surf Ranch</li>
                        <li>In negotiation with Surf Lakes</li>
                        <li>Adjustable resistance and slope</li>
                        <li>Real-time measurement and feedback</li>
                        <li>Soft surface for safety and coordination</li>
                    </ul>
                </div>
            </div>

            <div class="project-card" onclick="window.open('https://www.motion-reporter.com', '_blank')">
                <div class="project-image bg-3">
                    🏥
                    <div class="project-badge">Stealth</div>
                </div>
                <div class="project-content">
                    <div class="project-category">Health Tech Innovation</div>
                    <h3 class="project-title">MotionReporter Technologies</h3>
                    <p class="project-description">Founder & Chief Product Officer revolutionizing physical therapy. Designing breakthrough solutions to overcome plateaus in recovery through innovative motion analysis and reporting systems.</p>
                    <ul class="project-highlights">
                        <li>Addressing critical gaps in PT recovery</li>
                        <li>Patent-pending technology</li>
                        <li>Clinical research partnerships in development</li>
                        <li>Currently seeking investment and research partners</li>
                    </ul>
                </div>
            </div>

            <div class="project-card" onclick="window.open('https://www.sfmta.com', '_blank')">
                <div class="project-image bg-4">
                    🚇
                </div>
                <div class="project-content">
                    <div class="project-category">Transit UX/UI + Strategy</div>
                    <h3 class="project-title">SFMTA Website Redesign</h3>
                    <p class="project-description">Led comprehensive UX/UI design strategy for San Francisco Municipal Transportation Agency serving 700,000+ daily riders. Created digital experiences where clarity and trust are paramount—people need to know exactly where they're going.</p>
                    <ul class="project-highlights">
                        <li>Complete website redesign and information architecture</li>
                        <li>Extensive user research across diverse populations</li>
                        <li>High-stakes wayfinding and decision-making flows</li>
                        <li>Accessibility-first design approach</li>
                    </ul>
                </div>
            </div>

            <div class="project-card" onclick="window.open('https://www.caltrain.com', '_blank')">
                <div class="project-image bg-5">
                    🚆
                </div>
                <div class="project-content">
                    <div class="project-category">Transit UX/UI + Strategy</div>
                    <h3 class="project-title">Caltrain Digital Experience</h3>
                    <p class="project-description">Redesigned website UX/UI for major Bay Area commuter rail connecting San Francisco to Silicon Valley. Focused on intuitive information architecture and real-time updates for 60,000+ daily riders.</p>
                    <ul class="project-highlights">
                        <li>Streamlined schedule and route planning</li>
                        <li>Real-time mapping of trains, stations and amenities</li>
                        <li>Real-time service alerts and updates</li>
                        <li>Mobile-first responsive design</li>
                        <li>Clear fare and ticketing information</li>
                    </ul>
                </div>
            </div>

            <div class="project-card" onclick="window.open('https://www.inkedesign.net/sfo', '_blank')">
                <div class="project-image">
                    <img src="https://images.squarespace-cdn.com/content/v1/59b9f632d55b416f121dab8d/1721688888809-OKMLPZT3JI00S0ZIZ18K/SFO-Brand+Guidelines-02.png?format=2500w" alt="Description">
                    <div class="project-badge">Featured</div>
                </div>
                <div class="project-content">
                    <div class="project-category">Branding + Marketing</div>
                    <h3 class="project-title">SFO Airport Rebranding</h3>
                    <p class="project-description">Comprehensive rebranding and marketing design for San Francisco International Airport serving 50M+ annual passengers. Designed for extreme diversity: international travelers, stressed families, business executives, accessibility needs—all navigating high-stakes decisions under time pressure.</p>
                    <ul class="project-highlights">
                        <li>Complete brand identity and marketing rollouts</li>
                        <li>Multi-language marketing strategy</li>
                        <li>Deep user research and testing</li>
                        <li>Consistency across all touchpoints</li>
                    </ul>
                </div>
            </div>

            <div class="project-card" onclick="window.open('https://www.inkedesign.net/nvta-vine', '_blank')">
                <div class="project-image bg-7">
                    🍇
                </div>
                <div class="project-content">
                    <div class="project-category">Transit Branding</div>
                    <h3 class="project-title">Napa Valley VINE Transit</h3>
                    <p class="project-description">Complete rebranding and bus design for Napa Valley Transportation Authority. Created interior and exterior bus experiencesthat reflects the region's wine country aesthetic while maintaining transit functionality.</p>
                    <ul class="project-highlights">
                        <li>Full brand identity development</li>
                        <li>Interior and exterior bus design</li>
                        <li>Marketing design</li>
                        <li>Cohesive visual system across all touchpoints</li>
                    </ul>
                </div>
            </div>

            <div class="project-card" onclick="window.open('https://www.inkedesign.net/forshore', '_blank')">
                <div class="project-image bg-8">
                    🌊
                </div>
                <div class="project-content">
                    <div class="project-category">Branding + Product Design</div>
                    <h3 class="project-title">ForShore Brand Development</h3>
                    <p class="project-description">Created complete brand identity and product design strategy for ForShore surf training technology. Positioning a revolutionary mechanical innovation in the surf training market.</p>
                    <ul class="project-highlights">
                        <li>Brand strategy and positioning</li>
                        <li>Visual identity system</li>
                        <li>Product photography and marketing</li>
                        <li>Website and digital presence</li>
                    </ul>
                </div>
            </div>

            <div class="project-card">
                <div class="project-image bg-9">
                    <img src="https://www.daytondailynews.com/resizer/v2/VQT3A5EYPBX3UHN4RVYHFSSCMI.jpg?auth=2e898ae7dd199b8e376cd9757d3efeb10377e9882a90a8bec079d58d3d5a425f&width=1600&height=900&smart=true
" alt="Description">
                </div>
                <div class="project-content">
                    <div class="project-category">Experiential Design</div>
                    <h3 class="project-title">MagicBusSF</h3>
                    <p class="project-description">Created immersive time-travel tour featuring synchronized video installations throughout San Francisco (2010-2016). Designed multi-sensory narrative experience blending physical journey with digital storytelling.</p>
                    <ul class="project-highlights">
                        <li>Custom video content synchronized to route</li>
                        <li>Historical narrative design</li>
                        <li>Multi-sensory passenger experience</li>
                        <li>Design bus interior and video (8 projectors) system experience</li>
                        <li>Ran for 6 years</li>
                    </ul>
                </div>
            </div>

            <div class="project-card">
                <div class="project-image bg-10">
                    ⚽
                </div>
                <div class="project-content">
                    <div class="project-category">Event Design + Innovation</div>
                    <h3 class="project-title">Dolores Park World Cup</h3>
                    <p class="project-description">Organized first-ever public World Cup viewing event in San Francisco's Dolores Park in 2006. Pioneered large-scale civic gathering format that became a city tradition.</p>
                    <ul class="project-highlights">
                        <li>First of its kind in San Francisco (2006)</li>
                        <li>Grew to 20,000 attendees</li>
                        <li>Produced 8 major city-sponsored events through 2019</li>
                        <li>Created new model for public civic gatherings</li>
                    </ul>
                </div>
            </div>

        </div>
    </section>

    <section class="section contact-section">
        <h2 class="section-title">Let's Connect</h2>
        <p style="font-size: 1.2rem; margin-bottom: 2rem;">Interested in collaboration, innovation, or just want to chat about design?</p>
        <div class="contact-links">
            <a href="mailto:peter@jungclaussen.com" class="contact-link">Email</a>
            <a href="https://www.linkedin.com/in/jungclaussen" class="contact-link" target="_blank">LinkedIn</a>
            <a href="https://www.instagram.com/forshoresurf" class="contact-link" target="_blank">Instagram</a>
        </div>
    </section>

    <script>
        // Smooth scroll
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({
                        behavior: 'smooth',
                        block: 'start'
                    });
                }
            });
        });

        // Parallax effect
        window.addEventListener('scroll', () => {
            const scrolled = window.pageYOffset;
            const hero = document.querySelector('.hero');
            if (hero && scrolled < window.innerHeight) {
                hero.style.transform = `translateY(${scrolled * 0.5}px)`;
                hero.style.opacity = 1 - (scrolled / window.innerHeight) * 0.8;
            }
        });
    </script>
</body>
</html>
