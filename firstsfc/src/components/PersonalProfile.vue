<script setup>
import { ref } from 'vue'

const currentYear = new Date().getFullYear()
const selectedImage = ref({ src: '', alt: '' })
const showModal = ref(false)

const openModal = (event) => {
  const img = event.target
  selectedImage.value = {
    src: img.src,
    alt: img.alt || 'Photo Preview'
  }
  showModal.value = true
}

const closeModal = () => {
  showModal.value = false
}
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
          <li class="nav-item"><a class="nav-link fw-semibold" href="#gallery">Photo gallery</a></li>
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

            
            <div class="portrait-wrapper mb-3">
              <img
                src="/Screenshot 2026-12-01 211227.png"
                alt="Holden Profile Picture"
                class="portrait-img img-fluid rounded-4"
              />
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
            <a href="#gallery" class="link-pill link-primary-grad">Photo Gallery ↗</a>
            <a
              href="https://www.youtube.com/watch?v=msSc7Mv0QHY&list=RDmsSc7Mv0QHY&start_radio=1"
              target="_blank"
              class="link-pill link-primary-grad"
            >
              Favorite Video ↗
            </a>
          </div>
        </div>

        
        <section id="side-gallery">
          <div class="bento-card p-4">
            <div class="d-flex justify-content-between align-items-center mb-4">
              <div>
                <span class="section-tag">Side Gallery</span>
                <h2 class="h4 fw-bold mb-0 mt-1">Side Gallery &amp; Mood</h2>
              </div>
              <span class="text-muted small">Click the photo to view</span>
            </div>

            <div class="row g-4 align-items-center">
              <div class="col-lg-8">
                <div class="row g-4">
                  <div class="col-md-6">
                    <div class="rounded-4 overflow-hidden border h-100">
                      <img
                        src="/carthetiya.jpg"
                        class="w-100 scrapbook-img clickable-img"
                        alt="Still my favorite character maybe"
                        @click="openModal"
                      />
                      <div class="p-3 bg-white text-center">
                        <span class="fw-semibold small text-dark">My main Aero DPS</span>
                      </div>
                    </div>
                  </div>
                  <div class="col-md-6">
                    <div class="rounded-4 overflow-hidden border h-100">
                      <img
                        src="/pgr.png"
                        class="w-100 scrapbook-img clickable-img"
                        alt="The game I played and build pgr"
                        @click="openModal"
                      />
                      <div class="p-3 bg-white text-center">
                        <span class="fw-semibold small text-dark">My Favorite wallpaper when reminding of pgr</span>
                      </div>
                    </div>
                  </div>
                  <div class="col-md-6">
                    <div class="rounded-4 overflow-hidden border h-100">
                      <img
                        src="/lucy.png"
                        class="w-100 scrapbook-img clickable-img"
                        alt="The best collab in history in gatcha"
                        @click="openModal"
                      />
                      <div class="p-3 bg-white text-center">
                        <span class="fw-semibold small text-dark">My favorite game collab and quote</span>
                      </div>
                    </div>
                  </div>
                  <div class="col-md-6">
                    <div class="rounded-4 overflow-hidden border h-100">
                      <img
                        src="/RobloxScreenShot20261130_224720907.png"
                        class="w-100 scrapbook-img clickable-img"
                        alt="The game I like to play currently"
                        @click="openModal"
                      />
                      <div class="p-3 bg-white text-center">
                        <span class="fw-semibold small text-dark">My favorite game in Roblox</span>
                      </div>
                    </div>
                  </div>
                </div>
              </div>

              
              <div class="col-lg-4">
                <div class="bento-card p-4 h-100 d-flex flex-column justify-content-center text-center border">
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
              </div>
            </div>
          </div>
        </section>

        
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

    
    <section id="gallery" class="mt-5">
      <div class="bento-card p-4">
        <div class="d-flex justify-content-between align-items-center mb-3">
          <div>
            <span class="section-tag">Photo Gallery</span>
            <h2 class="h4 fw-bold mb-0 mt-1">Photo Gallery</h2>
          </div>
          <span class="text-muted small">Click any photo to view</span>
        </div>

        <div class="row g-4">
          <div class="col-md-4">
            <div class="rounded-4 overflow-hidden border">
              <img src="/Screenshot 2026-12-01 215511.png" class="w-100 scrapbook-img clickable-img" alt="My group of friends in the state" @click="openModal" />
              <div class="p-3 bg-white text-center"><span class="fw-semibold small text-dark">Senior week off</span></div>
            </div>
          </div>
          <div class="col-md-4">
            <div class="rounded-4 overflow-hidden border">
              <img src="/Screenshot 2026-12-11 221507.png" class="w-100 scrapbook-img clickable-img" alt="Bike through the swamps" @click="openModal" />
              <div class="p-3 bg-white text-center"><span class="fw-semibold small text-dark">Bike through the swamps</span></div>
            </div>
          </div>
          <div class="col-md-4">
            <div class="rounded-4 overflow-hidden border">
              <img src="/Screenshot 2026-12-11 221418.png" class="w-100 scrapbook-img clickable-img" alt="My first interview to get a part time job" @click="openModal" />
              <div class="p-3 bg-white text-center"><span class="fw-semibold small text-dark">First interview of a part time job</span></div>
            </div>
          </div>
          <div class="col-md-4">
            <div class="rounded-4 overflow-hidden border">
              <img src="/Screenshot 2026-12-11 221532.png" class="w-100 scrapbook-img clickable-img" alt="Exploring the beach" @click="openModal" />
              <div class="p-3 bg-white text-center"><span class="fw-semibold small text-dark">Exploring the area</span></div>
            </div>
          </div>
          <div class="col-md-4">
            <div class="rounded-4 overflow-hidden border">
              <img src="/Screenshot 2026-12-11 221627.png" class="w-100 scrapbook-img clickable-img" alt="Digital arts mid terms" @click="openModal" />
              <div class="p-3 bg-white text-center"><span class="fw-semibold small text-dark">My midterms in Digital arts</span></div>
            </div>
          </div>
          <div class="col-md-4">
            <div class="rounded-4 overflow-hidden border">
              <img src="/Screenshot 2026-12-11 221709.png" class="w-100 scrapbook-img clickable-img" alt="Gasparilla Pirate Festival" @click="openModal" />
              <div class="p-3 bg-white text-center"><span class="fw-semibold small text-dark">Gasparilla Pirate Festival</span></div>
            </div>
          </div>
          <div class="col-md-4">
            <div class="rounded-4 overflow-hidden border">
              <img src="/Screenshot 2026-12-11 221910.png" class="w-100 scrapbook-img clickable-img" alt="Disney" @click="openModal" />
              <div class="p-3 bg-white text-center"><span class="fw-semibold small text-dark">Disney</span></div>
            </div>
          </div>
          <div class="col-md-4">
            <div class="rounded-4 overflow-hidden border">
              <img src="/Screenshot 2026-12-11 222006.png" class="w-100 scrapbook-img clickable-img" alt="Poor Dogy" @click="openModal" />
              <div class="p-3 bg-white text-center"><span class="fw-semibold small text-dark">My poor baby</span></div>
            </div>
          </div>
          <div class="col-md-4">
            <div class="rounded-4 overflow-hidden border">
              <img src="/Screenshot 2026-12-11 222051.png" class="w-100 scrapbook-img clickable-img" alt="Graduation photo" @click="openModal" />
              <div class="p-3 bg-white text-center"><span class="fw-semibold small text-dark">Graduation photo</span></div>
            </div>
          </div>
          <div class="col-md-4">
            <div class="rounded-4 overflow-hidden border">
              <img src="/Screenshot 2026-12-11 222143.png" class="w-100 scrapbook-img clickable-img" alt="Miami" @click="openModal" />
              <div class="p-3 bg-white text-center"><span class="fw-semibold small text-dark">Miami</span></div>
            </div>
          </div>
          <div class="col-md-4">
            <div class="rounded-4 overflow-hidden border">
              <img src="/Screenshot 2026-12-11 222217.png" class="w-100 scrapbook-img clickable-img" alt="Friend" @click="openModal" />
              <div class="p-3 bg-white text-center"><span class="fw-semibold small text-dark">My Friend</span></div>
            </div>
          </div>
          <div class="col-md-4">
            <div class="rounded-4 overflow-hidden border">
              <img src="/Screenshot 2026-12-11 222331.png" class="w-100 scrapbook-img clickable-img" alt="Finance class" @click="openModal" />
              <div class="p-3 bg-white text-center"><span class="fw-semibold small text-dark">Finance class</span></div>
            </div>
          </div>
          <div class="col-md-4">
            <div class="rounded-4 overflow-hidden border">
              <img src="/Screenshot 2026-12-11 222439.png" class="w-100 scrapbook-img clickable-img" alt="Tubing" @click="openModal" />
              <div class="p-3 bg-white text-center"><span class="fw-semibold small text-dark">Tubing</span></div>
            </div>
          </div>
          <div class="col-md-4">
            <div class="rounded-4 overflow-hidden border">
              <img src="/Screenshot 2026-12-11 222535.png" class="w-100 scrapbook-img clickable-img" alt="Winter smors" @click="openModal" />
              <div class="p-3 bg-white text-center"><span class="fw-semibold small text-dark">Smored</span></div>
            </div>
          </div>
          <div class="col-md-4">
            <div class="rounded-4 overflow-hidden border">
              <img src="/Screenshot 2026-12-11 222559.png" class="w-100 scrapbook-img clickable-img" alt="Going out" @click="openModal" />
              <div class="p-3 bg-white text-center"><span class="fw-semibold small text-dark">Just having fun</span></div>
            </div>
          </div>
        </div>
      </div>
    </section>
  </main>

  
  <footer class="text-center py-4 text-muted small">
    {{ currentYear }} People • I hope y'all are having fun and pls leave a like
  </footer>

  
  <div v-if="showModal" class="custom-modal-backdrop" @click.self="closeModal">
    <div class="modal-dialog modal-dialog-centered modal-lg w-100 px-3">
      <div class="modal-content rounded-4 border-0 shadow bg-white p-3">
        <div class="modal-header border-0">
          <h5 class="modal-title fw-bold">{{ selectedImage.alt }}</h5>
          <button type="button" class="btn-close" @click="closeModal" aria-label="Close"></button>
        </div>
        <div class="modal-body text-center pt-0">
          <img :src="selectedImage.src" :alt="selectedImage.alt" class="img-fluid rounded-3" style="max-height: 80vh;" />
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.clickable-img {
  cursor: pointer;
}

.custom-modal-backdrop {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.6);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1050;
}


</style>