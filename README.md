# QGC
QGC Sample Website
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Quirao Group of Companies (QGC)</title>
  <meta name="description" content="Quirao Group of Companies (QGC) — Enterprise holding company profile and subsidiaries." />
  <style>
    :root{
      --black:#000000;
      --white:#ffffff;
      --charcoal:#111111;
      --charcoal2:#1a1a1a;
      --gray:#8a8a8a;
      --border:#2a2a2a;
      --shadow: 0 14px 40px rgba(0,0,0,.65);
      --radius: 18px;
      --max: 1120px;
    }

    *{box-sizing:border-box}
    html,body{height:100%}
    body{
      margin:0;
      color:var(--white);
      background:var(--black);
      font-family: ui-sans-serif, system-ui, -apple-system, Segoe UI, Roboto, Helvetica, Arial, "Apple Color Emoji","Segoe UI Emoji";
      line-height:1.6;
      letter-spacing:.1px;
    }

    a{color:inherit; text-decoration:none}
    a:hover{text-decoration:underline}

    /* Layout */
    .wrap{max-width:var(--max); margin:0 auto; padding:24px 18px 84px}

    /* Top bar */
    .topbar{
      position:sticky;
      top:0;
      z-index:20;
      backdrop-filter: blur(10px);
      background: rgba(0,0,0,.78);
      border-bottom:1px solid var(--border);
    }
    .topbar-inner{
      max-width:var(--max);
      margin:0 auto;
      padding:14px 18px;
      display:flex;
      align-items:center;
      justify-content:space-between;
      gap:14px;
      flex-wrap:wrap;
    }

    .brand{
      display:flex;
      align-items:center;
      gap:12px;
    }
    .mark{
      width:34px; height:34px;
      border-radius:12px;
      background:var(--white);
    }
    .brand-title{display:flex; flex-direction:column; gap:2px}
    .brand-title strong{font-size:13px; letter-spacing:.6px; text-transform:uppercase}
    .brand-title span{font-size:12px; color:var(--gray)}

    .nav{
      display:flex;
      gap:10px;
      flex-wrap:wrap;
      align-items:center;
    }
    .nav a{
      font-size:12px;
      color:var(--gray);
      border:1px solid var(--border);
      background:rgba(255,255,255,.02);
      padding:8px 10px;
      border-radius:999px;
    }
    .nav a:hover{color:var(--white)}

    .search{
      display:flex;
      align-items:center;
      gap:10px;
      border:1px solid var(--border);
      background:rgba(255,255,255,.02);
      border-radius:14px;
      padding:9px 12px;
      min-width:260px;
    }
    .search input{
      width:100%;
      border:0;
      outline:0;
      background:transparent;
      color:var(--white);
      font-size:13px;
    }

    /* Hero */
    .hero{
      margin-top:18px;
      border:1px solid var(--border);
      border-radius:var(--radius);
      background: linear-gradient(180deg, var(--charcoal), #070707);
      box-shadow: var(--shadow);
      padding: 26px 22px;
      position:relative;
      overflow:hidden;
    }
    .hero:before{
      content:"";
      position:absolute;
      inset:-1px;
      background:
        radial-gradient(800px 240px at 15% 0%, rgba(255,255,255,.08), transparent 55%),
        radial-gradient(700px 240px at 85% 20%, rgba(255,255,255,.06), transparent 60%);
      pointer-events:none;
    }
    .hero > *{position:relative}

    .eyebrow{
      display:inline-flex;
      gap:10px;
      align-items:center;
      color:var(--gray);
      font-size:12px;
      letter-spacing:.5px;
      text-transform:uppercase;
      border:1px solid var(--border);
      background: rgba(255,255,255,.02);
      padding:8px 10px;
      border-radius:999px;
    }

    h1{
      margin:14px 0 10px;
      font-size:34px;
      letter-spacing:.2px;
      line-height:1.15;
    }
    .lead{
      margin:0;
      color:rgba(255,255,255,.86);
      max-width:90ch;
      font-size:14px;
    }

    .hero-grid{
      display:grid;
      grid-template-columns: repeat(12, 1fr);
      gap:14px;
      margin-top:18px;
    }
    .stat{
      grid-column: span 4;
      border:1px solid var(--border);
      background: rgba(0,0,0,.35);
      border-radius: var(--radius);
      padding: 14px 14px 12px;
    }
    .stat strong{display:block; font-size:12px; color:var(--gray); text-transform:uppercase; letter-spacing:.5px}
    .stat span{display:block; margin-top:6px; font-size:14px}

    /* Sections */
    section{
      margin-top:18px;
    }
    .section-head{
      display:flex;
      align-items:flex-end;
      justify-content:space-between;
      gap:14px;
      flex-wrap:wrap;
      margin: 6px 0 10px;
    }
    .section-head h2{margin:0; font-size:16px; letter-spacing:.3px}
    .section-head p{margin:0; font-size:12px; color:var(--gray); max-width:90ch}

    /* Cards */
    .grid{
      display:grid;
      grid-template-columns: repeat(12, 1fr);
      gap: 14px;
    }
    .card{
      grid-column: span 6;
      border:1px solid var(--border);
      border-radius: var(--radius);
      background: linear-gradient(180deg, var(--charcoal2), #0a0a0a);
      box-shadow: var(--shadow);
      padding: 16px 16px 14px;
    }
    .wide{grid-column: span 12}

    .kicker{
      display:flex;
      align-items:center;
      justify-content:space-between;
      gap:10px;
      flex-wrap:wrap;
    }
    .tag{
      font-size:11px;
      letter-spacing:.45px;
      text-transform:uppercase;
      color:var(--gray);
      border:1px solid var(--border);
      background: rgba(255,255,255,.02);
      padding:6px 10px;
      border-radius:999px;
      white-space:nowrap;
    }

    .title{margin:10px 0 6px; font-size:15px; letter-spacing:.2px}
    .slogan{margin:0 0 10px; color:rgba(255,255,255,.88); font-weight:600}
    .desc{margin:0; color:rgba(255,255,255,.84); font-size:13px}

    details{
      margin-top:12px;
      border-top:1px solid var(--border);
      padding-top:12px;
    }
    summary{
      cursor:pointer;
      list-style:none;
      font-size:12px;
      color:var(--gray);
      text-transform:uppercase;
      letter-spacing:.5px;
      user-select:none;
    }
    summary::-webkit-details-marker{display:none}
    .detail{
      margin-top:10px;
      display:grid;
      gap:10px;
    }
    .label{font-size:12px; color:var(--gray); text-transform:uppercase; letter-spacing:.5px; margin:0}
    .text{margin:4px 0 0; color:rgba(255,255,255,.86); font-size:13px}
    ul{margin:6px 0 0 18px; padding:0}
    li{margin:4px 0; color:rgba(255,255,255,.86); font-size:13px}

    /* Contact */
    .contact-row{
      display:grid;
      grid-template-columns: repeat(12, 1fr);
      gap:14px;
    }
    .contact-card{grid-column: span 6}

    .muted{color:var(--gray)}

    footer{
      margin-top:18px;
      border-top:1px solid var(--border);
      padding-top:16px;
      color:var(--gray);
      font-size:12px;
      display:flex;
      align-items:center;
      justify-content:space-between;
      flex-wrap:wrap;
      gap:10px;
    }

    .hidden{display:none !important}

    @media (max-width: 900px){
      h1{font-size:28px}
      .stat{grid-column: span 12}
      .card{grid-column: span 12}
      .contact-card{grid-column: span 12}
      .search{min-width:220px}
    }
  </style>
</head>
<body>
  <div class="topbar">
    <div class="topbar-inner">
      <div class="brand" aria-label="QGC">
        <div class="mark" aria-hidden="true"></div>
        <div class="brand-title">
          <strong>Quirao Group of Companies</strong>
          <span>Enterprise Holding Company</span>
        </div>
      </div>

      <div class="nav" aria-label="Navigation">
        <a href="#overview">Overview</a>
        <a href="#governance">Holding Profile</a>
        <a href="#businesses">Businesses</a>
        <a href="#contact">Contact</a>
      </div>

      <div class="search" role="search" aria-label="Search subsidiaries">
        <span class="muted" aria-hidden="true">Search</span>
        <input id="q" type="search" placeholder="Filter businesses (e.g., Powerbridge, Buildmaster)" />
      </div>
    </div>
  </div>

  <div class="wrap">

    <!-- HERO / OVERVIEW -->
    <section class="hero" id="overview">
      <span class="eyebrow">QGC • Holding Company</span>
      <h1>Ownership. Control. Scale.</h1>
      <p class="lead">Quirao Group of Companies (QGC) is a diversified Philippine holding company with strategic interests across construction supply, logistics, technology-driven commerce, food service, and utilities. QGC is built to create dominance through vertical integration—controlling supply, platforms, and execution—while maintaining disciplined operations and scalable systems.</p>
      <p class="lead" style="margin-top:10px;">QGC’s structure is designed to separate supply ownership, platform innovation, and execution, allowing each subsidiary to specialize, scale, and perform at enterprise standards.</p>

      <div class="hero-grid" aria-label="Key pillars">
        <div class="stat">
          <strong>Strategy</strong>
          <span>Vertical integration and clear business boundaries.</span>
        </div>
        <div class="stat">
          <strong>Discipline</strong>
          <span>Operational control, accountability, and execution excellence.</span>
        </div>
        <div class="stat">
          <strong>Scale</strong>
          <span>Systems designed to expand without chaos.</span>
        </div>
      </div>
    </section>

    <!-- HOLDING PROFILE -->
    <section id="governance">
      <div class="section-head">
        <h2>QGC — Holding Company Profile</h2>
        <p>Official Vision, Mission, Objectives, Slogan, and Core Values for the holding company.</p>
      </div>

      <div class="grid">
        <article class="card wide" data-name="QGC Holding Company">
          <div class="kicker">
            <span class="tag">QGC – HOLDING COMPANY</span>
            <span class="tag">Governance</span>
          </div>
          <div class="title">QGC – HOLDING COMPANY</div>
          <div class="slogan">Building Systems. Powering Growth.</div>

          <div class="detail">
            <div>
              <p class="label">Vision</p>
              <p class="text">To build a dominant, vertically integrated group of companies that lead their industries through control, efficiency, and disciplined execution.</p>
            </div>
            <div>
              <p class="label">Mission</p>
              <p class="text">To design, own, and scale businesses that deliver operational excellence, margin protection, and long-term growth through integrated systems and strong leadership.</p>
            </div>
            <div>
              <p class="label">Objectives</p>
              <ul>
                <li>Build market-leading subsidiaries in core industries</li>
                <li>Maintain operational control and financial discipline</li>
                <li>Drive sustainable, scalable growth across all businesses</li>
                <li>Create long-term enterprise value</li>
              </ul>
            </div>
            <div>
              <p class="label">Core Values</p>
              <ul>
                <li>Discipline</li>
                <li>Accountability</li>
                <li>Execution Excellence</li>
                <li>Strategic Thinking</li>
                <li>Long-Term Vision</li>
              </ul>
            </div>
          </div>
        </article>
      </div>
    </section>

    <!-- BUSINESSES -->
    <section id="businesses">
      <div class="section-head">
        <h2>Our Businesses</h2>
        <p>Each subsidiary profile includes its slogan, mission, vision, objectives, and core values.</p>
      </div>

      <div class="grid" id="bizGrid">

        <article class="card" data-name="Powerbridge Import Corporation">
          <div class="kicker">
            <span class="tag">Construction Supply</span>
            <span class="tag">Import • Wholesale</span>
          </div>
          <div class="title">POWERBRIDGE IMPORT CORPORATION</div>
          <div class="slogan">Direct Supply. Wholesale Prices.</div>
          <p class="desc">Powerbridge Import Corporation is the supply backbone of QGC, responsible for the importation, warehousing, and wholesale distribution of building materials. Powerbridge controls inventory, pricing, and supplier relationships to ensure stable supply, competitive wholesale pricing, and margin protection across the group.</p>
          <details>
            <summary>View mission, vision, objectives, values</summary>
            <div class="detail">
              <div><p class="label">Vision</p><p class="text">To be the most trusted wholesale building materials supplier in the region.</p></div>
              <div><p class="label">Mission</p><p class="text">To provide builders, contractors, and partners with reliable access to building materials through direct supply, transparent pricing, and disciplined distribution.</p></div>
              <div>
                <p class="label">Objectives</p>
                <ul>
                  <li>Secure direct import and supplier partnerships</li>
                  <li>Maintain distributor- and wholesale-level pricing</li>
                  <li>Ensure inventory availability and fast fulfillment</li>
                  <li>Support platform and partner growth through stable supply</li>
                </ul>
              </div>
              <div>
                <p class="label">Core Values</p>
                <ul>
                  <li>Reliability</li>
                  <li>Precision</li>
                  <li>Integrity</li>
                  <li>Consistency</li>
                  <li>Trust</li>
                </ul>
              </div>
            </div>
          </details>
        </article>

        <article class="card" data-name="Buildmaster Marketing Inc Buildmaster.ph">
          <div class="kicker">
            <span class="tag">Technology</span>
            <span class="tag">AI E-Commerce</span>
          </div>
          <div class="title">BUILDMASTER MARKETING INC. (Buildmaster.ph)</div>
          <div class="slogan">Faster. Smarter. Buildmaster.</div>
          <p class="desc">Buildmaster is an AI-powered construction e-commerce platform connecting builders, contractors, and institutions directly to verified suppliers. Asset-light and technology-driven, Buildmaster focuses on AI quotation, product recognition, digital ordering, and same-day or next-day delivery orchestration.</p>
          <details>
            <summary>View mission, vision, objectives, values</summary>
            <div class="detail">
              <div><p class="label">Vision</p><p class="text">To become the leading AI-powered construction commerce platform in the Philippines.</p></div>
              <div><p class="label">Mission</p><p class="text">To simplify construction procurement through intelligent technology, transparent pricing, and fast, reliable delivery.</p></div>
              <div>
                <p class="label">Objectives</p>
                <ul>
                  <li>Deploy AI-powered quotation and product recognition</li>
                  <li>Drive platform adoption among builders and institutions</li>
                  <li>Enable faster, smarter purchasing decisions</li>
                  <li>Scale nationwide as a construction commerce platform</li>
                </ul>
              </div>
              <div>
                <p class="label">Core Values</p>
                <ul>
                  <li>Innovation</li>
                  <li>Speed</li>
                  <li>Transparency</li>
                  <li>Customer-Centricity</li>
                  <li>Continuous Improvement</li>
                </ul>
              </div>
            </div>
          </details>
        </article>

        <article class="card" data-name="Brightline Trucking Corporation">
          <div class="kicker">
            <span class="tag">Logistics</span>
            <span class="tag">Trucking</span>
          </div>
          <div class="title">BRIGHTLINE TRUCKING CORPORATION</div>
          <div class="slogan">Moving Supply. Delivering Reliability.</div>
          <p class="desc">Brightline Trucking Corporation provides logistics, hauling, and delivery services supporting QGC’s supply and distribution ecosystem. With GPS-monitored fleets and disciplined operations, Brightline ensures timely, secure, and efficient movement of goods.</p>
          <details>
            <summary>View mission, vision, objectives, values</summary>
            <div class="detail">
              <div><p class="label">Vision</p><p class="text">To be a trusted logistics partner known for reliability and operational excellence.</p></div>
              <div><p class="label">Mission</p><p class="text">To deliver goods safely, efficiently, and on time through disciplined fleet operations and professional logistics management.</p></div>
              <div>
                <p class="label">Objectives</p>
                <ul>
                  <li>Ensure on-time delivery performance</li>
                  <li>Maintain fleet safety and efficiency</li>
                  <li>Support supply chain reliability across QGC</li>
                  <li>Expand logistics capacity in key regions</li>
                </ul>
              </div>
              <div>
                <p class="label">Core Values</p>
                <ul>
                  <li>Safety</li>
                  <li>Reliability</li>
                  <li>Accountability</li>
                  <li>Operational Discipline</li>
                  <li>Service Excellence</li>
                </ul>
              </div>
            </div>
          </details>
        </article>

        <article class="card" data-name="Piggly Foods Corporation PFC">
          <div class="kicker">
            <span class="tag">Food Holding</span>
            <span class="tag">Commissary</span>
          </div>
          <div class="title">PIGGLY FOODS CORPORATION (PFC)</div>
          <div class="slogan">Powering Food Brands Through Systems.</div>
          <p class="desc">Piggly Foods Corporation is QGC’s food holding and commissary arm, managing procurement, sourcing, and operational efficiencies for Paluto Seafood Grill & Restaurant and Sari-sari Manokan.</p>
          <details>
            <summary>View mission, vision, objectives, values</summary>
            <div class="detail">
              <div><p class="label">Vision</p><p class="text">To be a high-efficiency food holding company that strengthens brands through systems and supply control.</p></div>
              <div><p class="label">Mission</p><p class="text">To centralize food procurement and operations to improve margins, consistency, and scalability for QGC food brands.</p></div>
              <div>
                <p class="label">Objectives</p>
                <ul>
                  <li>Standardize procurement and sourcing</li>
                  <li>Improve food cost control and margins</li>
                  <li>Ensure supply consistency</li>
                  <li>Support scalable food brand growth</li>
                </ul>
              </div>
              <div>
                <p class="label">Core Values</p>
                <ul>
                  <li>Efficiency</li>
                  <li>Consistency</li>
                  <li>Quality Control</li>
                  <li>Accountability</li>
                  <li>Operational Excellence</li>
                </ul>
              </div>
            </div>
          </details>
        </article>

        <article class="card" data-name="Paluto Seafood Grill & Restaurant">
          <div class="kicker">
            <span class="tag">Food Service</span>
            <span class="tag">Seafood</span>
          </div>
          <div class="title">PALUTO SEAFOOD GRILL & RESTAURANT</div>
          <div class="slogan">Fresh Seafood. Real Experience.</div>
          <p class="desc">Paluto Seafood Grill & Restaurant offers a modern dampa-style dining experience featuring fresh seafood, Filipino flavors, and experiential dining designed for families and groups.</p>
          <details>
            <summary>View mission, vision, objectives, values</summary>
            <div class="detail">
              <div><p class="label">Vision</p><p class="text">To be the preferred seafood dining destination known for freshness and experience.</p></div>
              <div><p class="label">Mission</p><p class="text">To serve high-quality seafood meals through engaging, customer-driven dining experiences.</p></div>
              <div>
                <p class="label">Objectives</p>
                <ul>
                  <li>Deliver consistent food quality and service</li>
                  <li>Drive repeat customer visits</li>
                  <li>Strengthen brand experience and recall</li>
                  <li>Scale operations through standardized systems</li>
                </ul>
              </div>
              <div>
                <p class="label">Core Values</p>
                <ul>
                  <li>Freshness</li>
                  <li>Hospitality</li>
                  <li>Consistency</li>
                  <li>Customer Focus</li>
                  <li>Teamwork</li>
                </ul>
              </div>
            </div>
          </details>
        </article>

        <article class="card" data-name="Sari-sari Manokan">
          <div class="kicker">
            <span class="tag">Food Service</span>
            <span class="tag">Casual Dining</span>
          </div>
          <div class="title">SARI-SARI MANOKAN</div>
          <div class="slogan">Unli Rice. Unli Flavor.</div>
          <p class="desc">Sari-sari Manokan is a Filipino casual dining brand focused on value-driven meals, unlimited rice offerings, and mass-market accessibility.</p>
          <details>
            <summary>View mission, vision, objectives, values</summary>
            <div class="detail">
              <div><p class="label">Vision</p><p class="text">To be a leading Filipino casual dining brand built on value and consistency.</p></div>
              <div><p class="label">Mission</p><p class="text">To serve affordable, satisfying Filipino meals through fast, reliable service.</p></div>
              <div>
                <p class="label">Objectives</p>
                <ul>
                  <li>Maintain value pricing without sacrificing quality</li>
                  <li>Deliver consistent taste and service</li>
                  <li>Expand through scalable store formats</li>
                  <li>Build strong local market presence</li>
                </ul>
              </div>
              <div>
                <p class="label">Core Values</p>
                <ul>
                  <li>Value</li>
                  <li>Consistency</li>
                  <li>Speed</li>
                  <li>Customer Satisfaction</li>
                  <li>Team Discipline</li>
                </ul>
              </div>
            </div>
          </details>
        </article>

        <article class="card" data-name="Watergate Purified Drinking Water">
          <div class="kicker">
            <span class="tag">Utilities</span>
            <span class="tag">B2B Distribution</span>
          </div>
          <div class="title">WATERGATE PURIFIED DRINKING WATER</div>
          <div class="slogan">Reliable Water. Delivered Right.</div>
          <p class="desc">Watergate Purified Drinking Water specializes in bulk water trading and B2B distribution, focusing on efficiency, reliability, and scalable water supply networks.</p>
          <details>
            <summary>View mission, vision, objectives, values</summary>
            <div class="detail">
              <div><p class="label">Vision</p><p class="text">To be a trusted B2B water supplier known for reliability and scale.</p></div>
              <div><p class="label">Mission</p><p class="text">To provide consistent and dependable water supply through efficient distribution systems.</p></div>
              <div>
                <p class="label">Objectives</p>
                <ul>
                  <li>Strengthen B2B water trading networks</li>
                  <li>Ensure supply reliability and quality</li>
                  <li>Optimize distribution efficiency</li>
                  <li>Support partner growth through dependable service</li>
                </ul>
              </div>
              <div>
                <p class="label">Core Values</p>
                <ul>
                  <li>Reliability</li>
                  <li>Quality</li>
                  <li>Efficiency</li>
                  <li>Integrity</li>
                  <li>Service Commitment</li>
                </ul>
              </div>
            </div>
          </details>
        </article>

      </div>
    </section>

    <!-- CONTACT -->
    <section id="contact">
      <div class="section-head">
        <h2>Contact</h2>
        <p>Use this section for official inquiries, partnerships, and corporate coordination.</p>
      </div>

      <div class="contact-row">
        <article class="card contact-card" data-name="Contact Corporate">
          <div class="kicker">
            <span class="tag">Corporate</span>
            <span class="tag">Holding Company</span>
          </div>
          <div class="title">QGC Corporate Office</div>
          <p class="desc">Add official address, email, and phone details here. Keep this factual and minimal.</p>
          <details>
            <summary>Suggested fields</summary>
            <div class="detail">
              <div><p class="label">Email</p><p class="text">corporate@yourdomain.com</p></div>
              <div><p class="label">Phone</p><p class="text">+63 XXX XXX XXXX</p></div>
              <div><p class="label">Address</p><p class="text">(Add address here)</p></div>
            </div>
          </details>
        </article>

        <article class="card contact-card" data-name="Partnerships">
          <div class="kicker">
            <span class="tag">Partnerships</span>
            <span class="tag">B2B</span>
          </div>
          <div class="title">Partnership Inquiries</div>
          <p class="desc">For supplier onboarding, institutional accounts, logistics coordination, and strategic partnerships, route inquiries to the appropriate subsidiary point-of-contact.</p>
          <details>
            <summary>Routing (example)</summary>
            <div class="detail">
              <div><p class="label">Powerbridge</p><p class="text">Wholesale supply • import • warehousing</p></div>
              <div><p class="label">Buildmaster</p><p class="text">Platform • AI quotation • digital procurement</p></div>
              <div><p class="label">Brightline</p><p class="text">Hauling • delivery • logistics operations</p></div>
            </div>
          </details>
        </article>
      </div>
    </section>

    <footer>
      <div>© <span id="year"></span> Quirao Group of Companies (QGC). All rights reserved.</div>
      <div>Monochrome enterprise standard • Black / White / Gray</div>
    </footer>

  </div>

  <script>
    const input = document.getElementById('q');
    const cards = Array.from(document.querySelectorAll('#bizGrid [data-name]'));

    function norm(s){ return (s||'').toLowerCase().trim(); }

    function filter(){
      const q = norm(input.value);
      cards.forEach(c => {
        const hay = norm(c.getAttribute('data-name') + ' ' + c.textContent);
        const ok = !q || hay.includes(q);
        c.classList.toggle('hidden', !ok);
      });
    }

    input.addEventListener('input', filter);
    document.getElementById('year').textContent = new Date().getFullYear();
    filter();
  </script>
</body>
</html>
