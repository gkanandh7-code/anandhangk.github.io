# anandhangk

<!-- Save this file as index.html and push to a GitHub Pages repository (or open locally) -->
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Anandhan GK — Civil Engineering Portfolio</title>
  <meta name="description" content="Portfolio of Anandhan GK — Civil Engineering student. Projects, skills and contact." />

  <!-- Simple, modern styles -->
  <style>
    :root{
      --bg:#0f1724; --card:#0b1220; --muted:#9aa4b2; --accent:#5dd6a3;
      --glass: rgba(255,255,255,0.04);
      font-family: Inter, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
    }
    *{box-sizing:border-box}
    body{margin:0;background:linear-gradient(180deg,#071020 0%,#081229 60%);color:#e6eef6;line-height:1.5}
    .container{max-width:1000px;margin:36px auto;padding:24px}
    header{display:flex;align-items:center;gap:16px}
    .avatar{
      width:84px;height:84px;border-radius:14px;background:linear-gradient(135deg,var(--accent),#2fc2b0);
      display:flex;align-items:center;justify-content:center;font-weight:700;color:#042427;font-size:28px;box-shadow:0 6px 18px rgba(0,0,0,0.6)
    }
    h1{margin:0;font-size:28px}
    p.lead{color:var(--muted);margin:6px 0 0}

    nav{margin-top:18px;display:flex;gap:10px;flex-wrap:wrap}
    .nav-btn{background:var(--glass);padding:8px 12px;border-radius:10px;color:var(--muted);text-decoration:none;font-size:14px}

    main{display:grid;grid-template-columns:1fr 320px;gap:20px;margin-top:22px}
    @media (max-width:900px){main{grid-template-columns:1fr}}
    .card{background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.015));padding:18px;border-radius:14px;box-shadow:0 6px 18px rgba(5,12,20,0.6);border:1px solid rgba(255,255,255,0.03)}
    .section-title{font-size:16px;margin:0 0 12px;color:#dff5ec}

    /* Projects list */
    .projects{display:grid;gap:12px}
    .project{display:block;padding:14px;border-radius:10px;background:rgba(255,255,255,0.02);text-decoration:none;color:inherit}
    .project h3{margin:0;font-size:16px}
    .project p{margin:6px 0 0;color:var(--muted);font-size:14px}

    /* Sidebar */
    aside .profile-info{display:flex;flex-direction:column;gap:8px}
    .meta{font-size:14px;color:var(--muted)}
    .skills{display:flex;flex-wrap:wrap;gap:8px;margin-top:8px}
    .skill{background:rgba(255,255,255,0.03);padding:6px 8px;border-radius:8px;font-size:13px;color:var(--muted)}

    /* Contact */
    .contact-btn{display:inline-block;background:var(--accent);color:#042427;padding:10px 14px;border-radius:10px;text-decoration:none;font-weight:600}

    footer{margin-top:26px;text-align:center;color:var(--muted);font-size:13px}
    /* small utilities */
    .muted{color:var(--muted)}
    .tag{font-size:12px;padding:6px 8px;background:rgba(255,255,255,0.02);border-radius:8px}
  </style>
</head>
<body>
  <div class="container">
    <header>
      <div class="avatar" aria-hidden="true">AG</div>
      <div>
        <h1>Anandhan GK</h1>
        <p class="lead">Second Year Civil Engineering student — project portfolios, drawings, site experience summaries.</p>
        <nav>
          <a class="nav-btn" href="#about">About</a>
          <a class="nav-btn" href="#projects">Projects</a>
          <a class="nav-btn" href="#skills">Skills</a>
          <a class="nav-btn" href="#contact">Contact</a>
        </nav>
      </div>
    </header>

    <main>
      <!-- Main column -->
      <section>
        <article id="about" class="card" aria-labelledby="about-title">
          <h2 id="about-title" class="section-title">About Me</h2>
          <p class="muted">Hello — I'm <strong>Anandhan GK</strong>, a Civil Engineering student passionate about structural design, surveying and construction methods. I enjoy turning sketches and site data into neat structural drawings and practical solutions.</p>
          <p style="margin-top:12px" class="muted"><strong>Career goal:</strong> Gain internship experience in structural design/site supervision and build a portfolio of projects demonstrating problem solving and CAD proficiency.</p>
        </article>

        <article id="projects" class="card" style="margin-top:14px">
          <h2 class="section-title">Selected Projects</h2>
          <div class="projects">
            <!-- Project 1 -->
            <a class="project" href="#" target="_blank">
              <h3>Reinforced Concrete Beam Design (Course Project)</h3>
              <p>Design and detailing of a simply supported RC beam as per IS456. Includes calculations, bending reinforcement layout and shear checks.</p>
            </a>

            <!-- Project 2 -->
            <a class="project" href="#" target="_blank">
              <h3>Topographic Survey Report</h3>
              <p>Site survey using total station, contour generation and CAD plan with spot levels. Prepared quantity takeoffs for earthwork.</p>
            </a>

            <!-- Project 3 -->
            <a class="project" href="#" target="_
