# Scottie-demo-landing-page
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>LeadEngine for Financial Advisors</title>
    <style>
        /* CSS Reset & Normalization */
        :root {
            --brand-blue: #0a2b4c;
            --brand-gold: #c5b358;
            --text-dark: #1a1a1a;
            --text-light: #f5f5f5;
            --bg-light: #ffffff;
            --bg-gray: #f7f9fc;
            --font-primary: 'Inter', sans-serif;
        }

        *, *::before, *::after {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        html, body {
            overflow-x: hidden;
            scroll-behavior: smooth;
        }

        body {
            font-family: var(--font-primary);
            font-size: 18px;
            line-height: 1.7;
            color: var(--text-dark);
            background-color: var(--bg-light);
            -webkit-font-smoothing: antialiased;
            -moz-osx-font-smoothing: grayscale;
        }

        img, video, iframe {
            max-width: 100%;
            height: auto;
        }

        /* --- Global Styles --- */
        .container {
            width: 100%;
            max-width: 800px;
            margin: 0 auto;
            padding: 0 20px;
        }

        .section {
            padding: 80px 0;
        }

        .section--gray {
            background-color: var(--bg-gray);
        }

        h1, h2, h3 {
            font-family: 'Georgia', serif;
            font-weight: 700;
            line-height: 1.2;
            color: var(--brand-blue);
        }

        h1 {
            font-size: 3.5rem;
            margin-bottom: 0.5em;
        }
        
        h2 {
            font-size: 2.5rem;
            text-align: center;
            margin-bottom: 1em;
        }

        h3 {
            font-size: 1.5rem;
            margin-bottom: 0.75em;
        }

        p {
            margin-bottom: 1em;
            max-width: 65ch; /* Improves readability */
        }

        .center-text {
            text-align: center;
        }

        .preheader {
            color: var(--brand-gold);
            font-weight: 700;
            text-transform: uppercase;
            letter-spacing: 1.5px;
            margin-bottom: 1rem;
        }

        .subheader {
            font-size: 1.25rem;
            color: #4a4a4a;
            max-width: 600px;
            margin: 0 auto 1.5rem auto;
        }
        
        .cta-button {
            display: inline-block;
            background-color: var(--brand-gold);
            color: var(--brand-blue);
            font-weight: 700;
            text-decoration: none;
            padding: 18px 36px;
            border-radius: 8px;
            font-size: 1.1rem;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(0,0,0,0.1);
            border: none;
            cursor: pointer;
        }

        .cta-button:hover {
            transform: translateY(-3px);
            box-shadow: 0 6px 20px rgba(0,0,0,0.15);
        }
        
        .fascination-headline {
            font-size: 2.2rem;
            color: var(--brand-blue);
            text-align: center;
            font-style: italic;
            font-family: 'Georgia', serif;
            margin-bottom: 2rem;
            padding: 1rem;
            border-left: 5px solid var(--brand-gold);
            background-color: #fff;
            box-shadow: 0 2px 10px rgba(0,0,0,0.05);
        }
        
        /* Hero Section */
        .hero {
            background-color: var(--bg-gray);
            text-align: center;
            padding-top: 100px;
            padding-bottom: 100px;
        }
        
        .vsl-container {
            width: 100%;
            max-width: 640px;
            margin: 2rem auto 2.5rem auto;
            border-radius: 12px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            cursor: pointer;
            position: relative;
            aspect-ratio: 16 / 9;
            background-color: #000;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .vsl-container::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: url('https://placehold.co/640x360/0a2b4c/c5b358?text=Click+To+Play') center center/cover;
            filter: blur(2px);
            opacity: 0.8;
            border-radius: 12px;
            z-index: 1;
        }

        .play-button {
            width: 90px;
            height: 90px;
            background-color: rgba(255, 255, 255, 0.8);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            position: relative;
            z-index: 2;
        }

        .play-button::after {
            content: '';
            width: 0;
            height: 0;
            border-style: solid;
            border-width: 20px 0 20px 35px;
            border-color: transparent transparent transparent var(--brand-gold);
            margin-left: 5px;
        }

        /* Problem Section */
        .problem-content p {
            margin-left: auto;
            margin-right: auto;
        }
        
        /* Bullet Points */
        .benefit-list {
            list-style: none;
            padding: 0;
            margin: 2rem 0;
        }
        .benefit-list li {
            font-size: 1.1rem;
            padding: 1rem 1rem 1rem 2.5rem;
            margin-bottom: 1rem;
            position: relative;
            background: #fff;
            border-radius: 8px;
            box-shadow: 0 2px 5px rgba(0,0,0,0.05);
        }
        .benefit-list li::before {
            content: '✓';
            color: var(--brand-gold);
            font-weight: 900;
            font-size: 1.5rem;
            position: absolute;
            left: 1rem;
            top: 50%;
            transform: translateY(-50%);
        }
        
        /* Objections/FAQ Section */
        .faq-item {
            background: #fff;
            padding: 1.5rem;
            border-radius: 8px;
            margin-bottom: 1rem;
            border-left: 4px solid var(--brand-blue);
        }

        /* Offer Section */
        .offer-box {
            background: var(--bg-light);
            border: 2px solid var(--brand-gold);
            padding: 2rem;
            border-radius: 12px;
            text-align: center;
            box-shadow: 0 5px 25px rgba(0,0,0,0.08);
        }
        
        .offer-price {
            font-size: 2.5rem;
            font-weight: 700;
            color: var(--brand-blue);
            margin: 1rem 0;
        }

        .price-strike {
            text-decoration: line-through;
            color: #999;
            font-size: 1.2rem;
            margin-left: 10px;
        }

        .urgency-text {
            margin-top: 1.5rem;
            font-style: italic;
            color: #555;
        }
        
        /* Responsive Design */
        @media (max-width: 768px) {
            h1 { font-size: 2.5rem; }
            h2, .fascination-headline { font-size: 2rem; }
            .section { padding: 60px 0; }
        }

    </style>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;700&display=swap" rel="stylesheet">
</head>
<body>

    <!-- 1. INTERRUPT (HERO SECTION) -->
    <section class="hero">
        <div class="container">
            <p class="preheader">For Financial Advisors & Wealth Managers</p>
            <h1>Get 1–2 High-Quality Client Meetings Booked On Your Calendar Every Single Week</h1>
            <p class="subheader">Without spending another minute cold prospecting, sending awkward DMs, or worrying about compliance.</p>
            
            <div class="vsl-container" role="button" aria-label="Play Video">
                <div class="play-button"></div>
            </div>

            <a href="#offer-section" class="cta-button">Apply To See If You Qualify</a>
        </div>
    </section>
    
    <!-- 2. ENGAGE & AGITATE (PROBLEM IDENTIFICATION) -->
    <section class="section">
        <div class="container problem-content center-text">
            <h2 class="fascination-headline">The Hidden 'Client-Bleed' That’s Quietly Costing Your Practice Six Figures A Year.</h2>
            
            <p>Does this sound familiar?</p>

            <p>You wake up, grab your coffee, and open your calendar… only to see wide-open spaces staring back at you.</p>

            <p>A mild wave of anxiety hits. You know you *should* be prospecting.</p>

            <p>So you open LinkedIn. You scroll through your feed, send a few generic connection requests, and maybe even force yourself to send a "hope you're well" message that you know will be ignored.</p>
            
            <p>Hours pass. The results? Nothing. Zero replies. Zero meetings booked. Just that sinking feeling that you’re spinning your wheels.</p>

            <p>You’ve tried other things. Maybe you hired one of those lead-gen agencies that promised you the world, only to deliver a list of unqualified names who never show up to the call.</p>
            
            <p>Or you bought a course on social selling, but the videos are still sitting there, unwatched. Because who has the time between client reviews, market analysis, and endless compliance paperwork?</p>
            
            <p>The cost of doing nothing here is severe.</p>
            
            <p>It’s not just the missed revenue from clients you never meet. It's the constant, low-grade stress that follows you home, making you less present with your family. It's the professional stagnation, watching other advisors grow their AUM while yours stays flat.</p>
            
            <p>But what if there was a way to fill your calendar with qualified prospects… without you doing any of the outreach yourself?</p>
        </div>
    </section>

    <!-- 3. EDUCATE (ORIGIN STORY) -->
    <section class="section section--gray">
        <div class="container">
            <h2 class="fascination-headline">The 3-Step 'Authority Engine' That Turns Cold LinkedIn Connections Into Hot, Qualified Appointments.</h2>

            <p class="center-text">For years, we watched advisors struggle with the same broken model.</p>

            <p>The industry tells you to "build your brand" and "post content." But that's a slow, unpredictable grind. Then, lead-gen agencies came along with a different approach: volume. They use bots and spammy scripts to message thousands of people, hoping something sticks.</p>

            <p>This "spray and pray" method is why most prospecting fails. It’s impersonal, salesy, and a huge compliance risk. It positions you as a commodity, not a trusted authority.</p>

            <p>After analyzing thousands of outreach campaigns, we found the truth:</p>

            <p>High-net-worth individuals don't respond to volume. They respond to targeted, respectful, and relevant outreach that speaks to their specific situation. And they are FAR more likely to engage when the conversation is handled by a human who understands the financial world.</p>

            <p>This led to a breakthrough. We developed a system that does the opposite of everyone else. It’s not about volume. It’s about precision.</p>

            <p>We call it the <strong>Compliance-First Authority System</strong>. It’s a complete done-for-you service where our trained setters use a proprietary, compliance-friendly process to identify your ideal clients, start value-driven conversations, and book qualified meetings directly into your calendar.</p>
        </div>
    </section>

    <!-- 4. PRESENT THE GODFATHER OFFER (SOLUTION REVELATION) -->
    <section class="section">
        <div class="container">
            <h2 class="fascination-headline">Our Team Will Run Your Entire Client Acquisition System For You—Booking 1-2 Qualified Meetings On Your Calendar Every Week.</h2>
            
            <p>Imagine waking up on Monday morning, not to an empty calendar, but to email notifications: "New Appointment: Discovery Call with John Doe" and "New Appointment: Introductory Meeting with Jane Smith."</p>
            
            <p>These aren't low-quality leads. These are qualified prospects who match your ideal client profile, who have been professionally vetted, and who are expecting your call.</p>
            
            <p>This is what our system delivers. It’s a predictable flow of opportunities, so you can stop hunting for clients and focus on serving them.</p>

            <ul class="benefit-list">
                <li><strong>Done-For-You LinkedIn Campaigns…</strong> so you can finally stop wasting 10+ hours a week on fruitless prospecting… and become the sought-after advisor who only spends time closing qualified clients.</li>
                <li><strong>A Dedicated, Financially-Trained Setter…</strong> so you can feel confident that a human professional is representing your practice correctly… and be seen as the premier authority in your niche.</li>
                <li><strong>A Library of Compliance-Friendly Messaging…</strong> so you can eliminate the constant fear of getting a slap on the wrist from compliance… and operate with the peace of mind of a fully protected rainmaker.</li>
                <li><strong>Proprietary LinkedIn Search & Targeting…</strong> so we connect you only with high-value prospects that match your ideal client profile… turning you into a magnet for high-net-worth individuals.</li>
                <li><strong>Hands-Free Appointment Booking…</strong> so you can remove yourself from the tedious back-and-forth of scheduling… and live like a top executive whose calendar is managed for them.</li>
                <li><strong>A Complete LinkedIn Bio Revamp…</strong> so your profile instantly builds trust and authority with prospects *before* we even send a message… making you the obvious choice in a sea of competitors.</li>
                <li><strong>1-on-1 Onboarding Strategy Call…</strong> so we can deeply understand your practice and ideal client from day one… allowing you to be the visionary while we execute your growth plan.</li>
                <li><strong>Detailed Email Recaps For Every Booked Call…</strong> so you walk into every meeting fully prepared with the prospect’s details and context… positioning you as the advisor who is always one step ahead.</li>
                <li><strong>Zero Time Spent in Your LinkedIn Inbox…</strong> so you can reclaim your mental energy and focus on revenue-generating activities… and transform from a stressed-out prospector to a focused CEO.</li>
                <li><strong>A Predictable Stream of 1-2+ Qualified Meetings Weekly…</strong> so you can end the gut-wrenching 'feast or famine' cycle for good… and build your practice with the stability of a true industry leader.</li>
                <li><strong>The Freedom To Focus Purely on Serving Clients…</strong> so you can do more of the work you actually love… and experience the personal and financial freedom you got into this business for.</li>
                <li><strong>More Time For Your Family and Life Outside of Work…</strong> so you can be present for the people who matter most without the constant anxiety of where your next client will come from… truly achieving the work-life balance others only talk about.</li>
            </ul>
        </div>
    </section>

    <!-- 5. PROOF (PRODUCT INTRODUCTION) -->
    <section class="section section--gray">
        <div class="container">
            <h2 class="fascination-headline">Here’s Exactly What We Do For You To Fill Your Calendar:</h2>
            <p class="center-text">This isn't a course. It's not a list of leads. It's a comprehensive, done-for-you client acquisition service.</p>

            <h3>The LeadEngine Complete Growth Package</h3>
            
            <p><strong>1. LinkedIn Profile Optimization:</strong> We rewrite and restructure your LinkedIn profile to be a conversion tool that instantly builds trust and authority with your ideal clients.</p>

            <p><strong>2. 1:1 Onboarding & Strategy:</strong> We kick things off with a deep-dive call to pinpoint your exact client avatar, service offerings, and growth goals. This becomes the blueprint for our campaigns.</p>

            <p><strong>3. Dedicated Setter From The Financial Industry:</strong> You get a dedicated outreach specialist who understands the nuances of the financial world to manage your campaigns with professionalism and expertise.</p>

            <p><strong>4. Full Campaign Management:</strong> We handle everything. The targeting, the connection requests, the multi-step messaging sequences, the follow-ups, and the final booking of the appointment. You don't lift a finger.</p>
            
            <p><strong>5. Compliance-Safe Scripting:</strong> We use pre-vetted messaging frameworks designed to start conversations and build relationships without making income claims or triggering compliance alerts.</p>

        </div>
    </section>
    
    <!-- 6. ADDRESS OBJECTIONS (FAQ SECTION) -->
    <section class="section">
        <div class="container">
            <h2 class="fascination-headline">Your Questions, Answered Honestly.</h2>
            
            <div class="faq-item">
                <h3>"The price of $7,500 for 6 months feels steep. How can I justify it?"</h3>
                <p>Consider the alternative. What is the cost of an empty calendar over the next 6 months? How much potential AUM are you missing out on? For most advisors, landing just ONE new client from our service covers the entire investment, and our goal is to put you in front of dozens of opportunities. This isn't an expense; it's an investment in predictable growth.</p>
            </div>

            <div class="faq-item">
                <h3>"I've been burned by lead-gen agencies before. How do I know your leads are high-quality?"</h3>
                <p>We know. That's why we're different. We don't just send you a name and number. Our setters are trained to have real conversations and qualify prospects based on criteria we establish with you during onboarding. We only book meetings with people who have a genuine interest and a potential need. You'll never be talking to time-wasters.</p>
            </div>

            <div class="faq-item">
                <h3>"I'm worried about compliance. Is this risky?"</h3>
                <p>This is the most common and important concern, which is why we built our entire system around it. We do NOT make specific financial claims or promises in our outreach. Our scripts are designed to build professional relationships and invite prospects to a conversation. We provide you with the frameworks that have been used safely by advisors across the country.</p>
            </div>
            
            <div class="faq-item">
                <h3>"I don't have time to manage another marketing campaign."</h3>
                <p>You don't have to. This is a 100% done-for-you service. Let me be clear: you are not managing anything. Your only time commitment is showing up to the qualified meetings we book for you. We handle literally everything else.</p>
            </div>
        </div>
    </section>

    <!-- 7. REVERSE THE RISK & CALL TO ACTION (OFFER STRUCTURE) -->
    <section id="offer-section" class="section section--gray">
        <div class="container">
            <h2 class="fascination-headline">Ready To Have Qualified Prospects Booked Directly On Your Calendar?</h2>

            <div class="offer-box">
                <h3>The LeadEngine 6-Month Growth Package</h3>
                <p>Everything you need to add 1-2+ qualified meetings to your calendar every week, completely done for you.</p>

                <div class="offer-price">
                    $7,500 for 6 Months
                    <span class="price-strike">$14,000</span>
                </div>
                
                <p>Our promise is straightforward: We execute our proven system to book 1-2 high-quality meetings for you per week. Your only job is to take the calls and close new business. We handle all the heavy lifting to make it happen.</p>

                <a href="#" class="cta-button">Apply Now To Secure Your Spot</a>

                <p class="urgency-text">
                    <strong>Please note:</strong> To ensure the highest quality of service and results, we can only partner with a limited number of new advisors each month. Spots are granted on a first-come, first-served basis to those who qualify.
                </p>
            </div>
        </div>
    </section>

</body>
</html>
