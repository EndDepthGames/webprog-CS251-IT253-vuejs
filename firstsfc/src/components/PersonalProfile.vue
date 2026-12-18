<script setup>
const currentYear = new Date().getFullYear()
</script>

<template>
  
  <div class="container pt-4 pb-3">
    <nav class="navbar navbar-expand-md bento-nav mx-auto px-4 py-2 shadow-sm">
      <a class="navbar-brand fw-bold brand-logo" href="#">HOLDEN</a>
      <button
        class="navbar-toggler border-0"
        type="button"
        data-bs-toggle="collapse"
        data-bs-target="#bentoNavbar"
      >
        <span class="navbar-toggler-icon"></span>
      </button>
      <div class="collapse navbar-collapse justify-content-end" id="bentoNavbar">
        <ul class="navbar-nav gap-md-3">
          <li class="nav-item"><a class="nav-link fw-semibold" href="#me">Me</a></li>
          <li class="nav-item"><a class="nav-link fw-semibold" href="#experience">Experience</a></li>
        </ul>
      </div>
    </nav>
  </div>

  
  <main id="me" class="container my-3 pb-5">
    <div class="row g-4 align-items-start">
      
      <div class="col-lg-4">
        <div class="bento-card p-3 d-flex flex-column text-center">
          <div>
            
            <div class="d-flex justify-content-between align-items-center mb-3">
              <span class="meta-pill">AGE 20 • PASIG</span>
              <span class="meta-text fw-bold">BSIT</span>
            </div>

            
            <div class="d-flex flex-wrap justify-content-center gap-2 my-3">
              <span class="trait-pill pill-blue">BSIT @ APC</span>
              <span class="trait-pill pill-indigo">Web Programming</span>
              <span class="trait-pill pill-cyan">Dog Lover</span>
              <span class="trait-pill pill-blue">Gamer</span>
              <span class="trait-pill pill-indigo">Manga &amp; Manhwa</span>
              <span class="trait-pill pill-cyan">Comsec Fan</span>
              <span class="trait-pill pill-soft">Pretty Friendly</span>
              <span class="trait-pill pill-soft">Watching Shows</span>
              <span class="trait-pill pill-alert">Not a fan of coding (still surviving!)</span>
            </div>
          </div>

          
          <p class="fst-italic text-muted small mb-0 mt-2">
            "Doing assignments if there is one."
          </p>
        </div>
      </div>

      
      <div class="col-lg-8 d-flex flex-column gap-4">
        
        <div class="bento-card p-4">
          <span class="section-tag mb-2 d-inline-block">About me in general</span>
          <h1 class="h2 fw-bold mb-3">
            Hello, I'm Holden, and I just want to have fun and just to survive this year (&gt;&lt;)
          </h1>
          <p class="text-secondary mb-3">
            I am a 20-year-old student in Information Technology, currently taking Web Programming.
            I enjoy learning new stuff—though not programming itself; I hate that part, while the rest is fine for me!
            I enjoy everything else; I'm a big dog lover, and I'm pretty friendly.
          </p>

          
          <div class="d-flex flex-wrap gap-2">
            <a href="https://github.com/EndDepthGames" target="_blank" class="link-pill link-primary-grad">
              GitHub (EndDepthGames) ↗
            </a>
            <a href="#experience" class="link-pill link-outline">My Courses ↗</a>
            <a
              href="https://www.youtube.com/watch?v=msSc7Mv0QHY&list=RDmsSc7Mv0QHY&start_radio=1"
              target="_blank"
              class="link-pill link-primary-grad"
            >
              Favorite Video ↗
            </a>
          </div>
        </div>

        
        <div class="bento-card p-4 d-flex flex-column justify-content-center text-center border">
          <div>
            <h2 class="h5 fw-bold mb-1">Current Mood &amp; Vibe</h2>
            <p class="text-muted small mb-3">
              What I'm usually doing when I'm not busy with schoolwork:
            </p>
          </div>
          <div class="vibe-box p-3 rounded-3">
            <div class="d-flex justify-content-between small fw-semibold mb-1">
              <span>🎮 Gaming / Reading Manhwa</span>
              <span class="text-primary">Online</span>
            </div>
            <div class="progress" style="height: 6px;">
              <div class="progress-bar bg-primary" style="width: 75%;"></div>
            </div>
          </div>
        </div>

        
        <div id="experience" class="bento-card p-4">
          <span class="section-tag mb-2 d-inline-block">Experience</span>
          <div class="row g-3 align-items-center">
            <div class="col-md-7">
              <ul class="list-unstyled mb-3 small experience-list">
                <li class="mb-2">
                  <strong>Web Programming:</strong> Building responsive websites using HTML5, CSS, JavaScript, and Bootstrap—still learning what to add and what not to add.
                </li>
                <li class="mb-2">
                  <strong>Mobile Programming:</strong> Currently trying to understand how Flutter works; not really good yet, but I know bits and pieces.
                </li>
                <li class="mb-2">
                  <strong>Comsec:</strong> Really liking it so far because it involves scans and finding things—I'm good at it, and it might be my main goal!
                </li>
              </ul>
              <div class="callout-box p-3 rounded-3 small">
                <strong>Quotes:</strong> Even side characters have their battles to fight..
              </div>
            </div>

            
            <div class="col-md-5">
              <div class="mini-table-card p-3 rounded-3">
                <div class="d-flex justify-content-between border-bottom pb-2 mb-2 small">
                  <span class="fw-semibold">Web Programming</span>
                  <span class="badge bg-primary-subtle text-primary">IN PROGRESS</span>
                </div>
                <div class="d-flex justify-content-between border-bottom pb-2 mb-2 small">
                  <span class="fw-semibold">Mobile Prog (Flutter)</span>
                  <span class="badge bg-info-subtle text-info-emphasis">LEARNING</span>
                </div>
                <div class="d-flex justify-content-between small">
                  <span class="fw-semibold">Comsec</span>
                  <span class="badge bg-success-subtle text-success">ALMOST FAVORITE</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </main>

  
  <footer class="text-center py-4 text-muted small">
    {{ currentYear }} People • I hope y'all are having fun and pls leave a like
  </footer>
</template>

<style scoped>

</style>