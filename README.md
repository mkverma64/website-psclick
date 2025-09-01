:root {
  --neon1: #00e5ff;
  --neon2: #ff0266;
  --neon3: #ffd700;
  --bg: #1a1a1a;
  --text: #ffffff;
}

body {
  margin: 0;
  font-family: 'Segoe UI', sans-serif;
  background: var(--bg);
  color: var(--text);
  cursor: none;
  scroll-behavior: smooth;
}
.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1.2rem 3rem;
  background-color: #f4f1ee; /* Classic off-white */
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
  position: sticky;
  top: 0;
  z-index: 999;
  transition: all 0.3s ease-in-out;
}
/* Base navbar styling */
.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1.2rem 2rem;
  background: linear-gradient(90deg, #ff6f61, #ffcc00, #00c9a7, #6a5acd);
  background-size: 400% 400%;
  animation: gradientFlow 15s ease infinite;
  box-shadow: 0 4px 10px rgba(0, 0, 0, 0.3);
  position: sticky;
  top: 0;
  z-index: 999;
}

@keyframes gradientFlow {
  0% { background-position: 0% 50%; }
  50% { background-position: 100% 50%; }
  100% { background-position: 0% 50%; }
}

.logo {
  font-size: 1.5rem;
  font-weight: bold;
  color: white;
  font-style: italic;
}

.nav-menu {
  display: flex;
}

.nav-links {
  list-style: none;
  display: flex;
  gap: 2rem;
}

.nav-links li a {
  text-decoration: none;
  color: #fff;
  font-size: 1rem;
  font-weight: 600;
  position: relative;
}

.nav-links li a::after {
  content: "";
  position: absolute;
  bottom: -5px;
  left: 0;
  width: 0;
  height: 2px;
  background-color: white;
  transition: width 0.3s ease;
}

.nav-links li a:hover::after {
  width: 100%;
}

/* Hamburger button (mobile only) */
.hamburger {
  display: none;
  font-size: 1.8rem;
  color: white;
  cursor: pointer;
}

/* Responsive Styles */
@media (max-width: 768px) {
  .hamburger {
    display: block;
  }

  .nav-menu {
    display: none;
    width: 100%;
  }

  .nav-menu.active {
    display: block;
    position: absolute;
    top: 70px;
    left: 0;
    background-color: rgba(0, 0, 0, 0.85);
    width: 100%;
    padding: 1rem 0;
  }

  .nav-links {
    flex-direction: column;
    align-items: center;
    gap: 1.5rem;
  }

  .nav-links li a {
    font-size: 1.2rem;
  }
}

.logo {
  font-size: 1.8rem;
  font-style: italic;
  font-weight: bold;
  color: #1e1e1e; /* Dark gray */
  letter-spacing: 1px;
}

.nav-links {
  list-style: none;
  display: flex;
  gap: 2rem;
}

.nav-links li a {
  text-decoration: none;
  color: #1e1e1e;
  font-size: 1rem;
  font-weight: 500;
  position: relative;
  transition: color 0.3s ease;
}

.nav-links li a::after {
  content: "";
  position: absolute;
  left: 0;
  bottom: -5px;
  width: 0;
  height: 2px;
  background-color: #8b0000; /* Classic deep red underline */
  transition: width 0.3s ease;
}

.nav-links li a:hover {
  color: #8b0000; /* On hover */
}

.nav-links li a:hover::after {
  width: 100%;
}

/* Reset & Base */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Georgia', serif;
  background-color: #9b7a7a;
  color: #222;
}

.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1.2rem 3rem;
  background: linear-gradient(90deg, #ff6f61, #ffcc00, #00c9a7, #6a5acd);
  background-size: 400% 400%;
  animation: gradientFlow 15s ease infinite;
  box-shadow: 0 4px 10px rgba(0, 0, 0, 0.3);
  position: sticky;
  top: 0;
  z-index: 999;
}

@keyframes gradientFlow {
  0% { background-position: 0% 50%; }
  50% { background-position: 100% 50%; }
  100% { background-position: 0% 50%; }
}

.logo {
  font-size: larger;
  font-style: italic;
  font-weight: bold;
  color: #fff;
}

.nav-links {
  list-style: none;
  display: flex;
  gap: 2rem;
}

.nav-links li a {
  text-decoration: none;
  color: #fff;
  font-size: 1rem;
  font-weight: 600;
  position: relative;
  transition: color 0.3s ease;
}

.nav-links li a::after {
  content: "";
  position: absolute;
  bottom: -5px;
  left: 0;
  width: 0;
  height: 2px;
  background-color: white;
  transition: width 0.3s ease;
}

.nav-links li a:hover {
  color: #ffd700; /* Gold on hover */
}

.nav-links li a:hover::after {
  width: 100%;
}
/* === ABOUT SECTION === */
.about-section {
  padding: 80px 20px;
  background: #070707;
  font-family: 'Segoe UI', sans-serif;
  text-align: center;
}

.about-content {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: center;
  gap: 40px;
  max-width: 1100px;
  margin: 0 auto;
}

.about-image .profile-pic {
  width: 280px;
  height: 280px;
  border-radius: 50%;
  object-fit: cover;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
  transition: transform 0.3s ease;
}
.lightning-frame {
  position: relative;
  width: 280px;
  height: 280px;
  border-radius: 50%;
  padding: 5px;
  box-shadow: 0 0 25px rgba(0, 255, 255, 0.5);
  animation: glowPulse 2s infinite ease-in-out;
  background: linear-gradient(145deg, #0ff, #09f);
}

.profile-pic {
  width: 100%;
  height: 100%;
  border-radius: 50%;
  object-fit: cover;
  display: block;
  position: relative;
  z-index: 2;
  /*border: 4px solid #000; /* inside border */
}

.lightning-frame::before {
  content: "";
  position: absolute;
  top: -8px;
  left: -8px;
  right: -8px;
  bottom: -8px;
  border-radius: 50%;
  background: radial-gradient(circle, #00ffff 0%, transparent 70%);
  opacity: 0.3;
  animation: lightning 1.5s infinite linear;
  z-index: 1;
  pointer-events: none;
}

.about-image .profile-pic:hover {
  transform: scale(1.05);
    box-shadow: 0 15px 40px rgba(90, 104, 211, 0.3);
}

.about-text {
  max-width: 600px;
  text-align: left;
}

.about-text h2 {
  font-size: 2rem;
  margin-bottom: 10px;
  color: #fdfbfb;
}

.about-text h2 span {
  color: #27ae60;
}

.about-text h3 {
  font-size: 1.3rem;
  color: #c3c0c0;
  margin-bottom: 5px;
}

.about-text h4 {
  font-size: 1rem;
  color: #888;
  margin-bottom: 20px;
}

.about-text p {
  font-size: 1.1rem;
  color: #333;
  line-height: 1.6;
  margin-bottom: 30px;
}

.buttons {
  display: flex;
  gap: 15px;
}

.btn {
  padding: 10px 20px;
  background-color: #27ae60;
  color: rgb(255, 255, 255);
  text-decoration: none;
  border-radius: 6px;
  font-weight: bold;
  transition: background 0.3s;
}

.btn:hover {
  background-color: #219150;
}

.btn.secondary {
  background-color: #333;
}

.btn.secondary:hover {
  background-color: #111;
}

/* Responsive */
@media (max-width: 768px) {
  .about-content {
    flex-direction: column;
  }

  .about-text {
    text-align: center;
  }
}
.about-section {
  opacity: 0;
  transform: translateY(50px);
  transition: all 0.8s ease;
}

.about-section.show {
  opacity: 1;
  transform: translateY(0);
}

/* Navigation Links */
.nav-links {
  list-style: none;
  display: flex;
  gap: 2rem;
}

.nav-links li a {
  text-decoration: none;
  color: #444;
  font-size: 1rem;
  font-weight: 500;
  position: relative;
  transition: color 0.3s ease;
}

.nav-links li a::after {
  content: "";
  position: absolute;
  left: 0;
  bottom: -5px;
  width: 0;
  height: 2px;
  background-color: #000;
  transition: width 0.3s ease;
}

.nav-links li a:hover {
  color: #000;
}

.nav-links li a:hover::after {
  width: 100%;
}

/* Responsive */
@media (max-width: 768px) {
  .navbar {
    flex-direction: column;
    align-items: flex-start;
    padding: 1rem 2rem;
  }

  .nav-links {
    flex-direction: column;
    gap: 1rem;
    width: 100%;
    margin-top: 1rem;
  }

  .nav-links li {
    width: 100%;
  }

  .nav-links li a {
    display: block;
    width: 100%;
  }
}


/* Responsive for smaller screens */
@media (max-width: 768px) {
  .about-content {
    flex-direction: column;
    text-align: center;
  }
  .profile-pic {
    margin-bottom: 1rem;
  }
}
.details-section {
  background: linear-gradient(135deg, var(--neon2), var(--neon3));
  padding: 2rem;
  border-radius: 12px;
  max-width: 800px;
  margin: 2rem auto;
  color: black;
  box-shadow: 0 0 20px var(--neon3);
}

.details-list {
  list-style: none;
  padding-left: 0;
  font-size: 1.1rem;
  line-height: 1.6;
}

.details-list li {
  margin-bottom: 0.8rem;
  padding-left: 1.5rem;
  position: relative;
  font-weight: 600;
}

.details-list li::before {
  content: "➤";
  position: absolute;
  left: 0;
  color: var(--neon1);
}
.social-contact {
  text-align: center;
  margin-top: 2rem;
}

.social-contact h3 {
  font-size: 1.8rem;
  margin-bottom: 1rem;
  text-shadow: 0 0 10px var(--neon2);
}
.image-modal {
  display: none;
  position: fixed;
  z-index: 999;
  padding-top: 80px;
  left: 0;
  top: 0;
  width: 100%;
  height: 100%;
  overflow: auto;
  background: rgba(0, 0, 0, 0.9);
}

.image-modal .modal-content {
  margin: auto;
  display: block;
  max-width: 90%;
  max-height: 80vh;
  border-radius: 10px;
  box-shadow: 0 0 30px var(--neon3);
  animation: zoomIn 0.4s;
}

.close-btn {
  position: absolute;
  top: 30px;
  right: 40px;
  color: var(--neon1);
  font-size: 40px;
  font-weight: bold;
  transition: 0.3s;
  cursor: pointer;
}

.close-btn:hover {
  color: var(--neon2);
}

@keyframes zoomIn {
  from { transform: scale(0.8); opacity: 0; }
  to { transform: scale(1); opacity: 1; }
}

.modal-content {
  max-width: 90%;
  max-height: 90%;
}

.close-btn {
  position: absolute;
  top: 30px;
  right: 50px;
  font-size: 2rem;
  color: #fff;
  cursor: pointer;
}


/* Hidden Section */
.hidden {
  display: none;
}
.modal-gallery {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  justify-content: center;
  margin-bottom: 1.5rem;
}

.modal-gallery img {
  width: 180px;
  height: 120px;
  object-fit: cover;
  border-radius: 8px;
  box-shadow: 0 0 12px var(--neon2);
  transition: transform 0.3s ease;
  cursor: pointer;
}

.modal-gallery img:hover {
  transform: scale(1.05);
  box-shadow: 0 0 20px var(--neon3);
}
/* Lightbox Fullscreen View */
.lightbox-modal {
  display: none;
  position: fixed;
  z-index: 9999;
  top: 0; left: 0;
  width: 100vw;
  height: 100vh;
  background: rgba(5, 5, 5, 0.98);
  justify-content: center;
  align-items: center;
}

.lightbox-content {
  max-width: 90%;
  max-height: 80vh;
  border-radius: 10px;
  box-shadow: 0 0 25px var(--neon3);
  animation: zoomIn 0.3s ease;
}

.lightbox-close {
  position: absolute;
  top: 30px;
  right: 40px;
  font-size: 40px;
  color: var(--neon2);
  font-weight: bold;
  cursor: pointer;
}

@keyframes zoomIn {
  from {
    opacity: 0;
    transform: scale(0.8);
  }
  to {
    opacity: 1;
    transform: scale(1);
  }
}
.lightbox-prev,
.lightbox-next {
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
  font-size: 50px;
  color: var(--neon1);
  cursor: pointer;
  padding: 10px;
  user-select: none;
  z-index: 10001;
}

.lightbox-prev { left: 20px; }
.lightbox-next { right: 20px; }

.download-btn {
  position: absolute;
  bottom: 30px;
  right: 30px;
  background: var(--neon2);
  color: #000;
  padding: 10px 18px;
  border-radius: 5px;
  font-size: 16px;
  text-decoration: none;
  box-shadow: 0 0 10px var(--neon2);
  transition: 0.3s;
}
.download-btn:hover {
  background: var(--neon3);
  color: white;
}

/* Lightbox Modal */
.image-modal {
  display: none;
  position: fixed;
  z-index: 999;
  top: 0; left: 0;
  width: 100%; height: 100%;
  background-color: rgba(0, 0, 0, 0.95);
  overflow: auto;
  text-align: center;
  padding-top: 80px;
}

.image-modal .modal-content {
  max-width: 90%;
  max-height: 80vh;
  border-radius: 12px;
  box-shadow: 0 0 30px var(--neon1);
  animation: zoomIn 0.3s;
}

.close-btn {
  position: absolute;
  top: 30px;
  right: 40px;
  color: var(--neon3);
  font-size: 40px;
  font-weight: bold;
  cursor: pointer;
}

.close-btn:hover {
  color: var(--neon2);
}

@keyframes zoomIn {
  from { transform: scale(0.8); opacity: 0; }
  to { transform: scale(1); opacity: 1; }
}
.services-section {
  padding: 4rem 2rem;
  text-align: center;
}

.services-grid {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 2rem;
  margin-top: 2rem;
}

.service-card {
  width: 220px;
  background: #111;
  border-radius: 10px;
  overflow: hidden;
  box-shadow: 0 0 20px var(--neon2);
  transition: transform 0.3s, box-shadow 0.3s;
  cursor: pointer;
}

.service-card img {
  width: 100%;
  height: 150px;
  object-fit: cover;
}

.service-card h3 {
  padding: 1rem;
  color: var(--neon1);
  font-size: 1.1rem;
}

.service-card:hover {
  transform: scale(1.05);
  box-shadow: 0 0 30px var(--neon3);
}

/* Modal Styles */
.service-modal {
  display: none;
  position: fixed;
  z-index: 999;
  left: 0; top: 0;
  width: 100%;
  height: 100%;
  background: rgba(10, 10, 10, 0.95);
  justify-content: center;
  align-items: center;
}

.modal-inner {
  background: #000;
  padding: 2rem;
  border-radius: 10px;
  max-width: 800px;
  text-align: center;
  box-shadow: 0 0 30px var(--neon1);
  position: relative;
}

.modal-inner img {
  max-width: 100%;
  border-radius: 10px;
  margin-bottom: 1rem;
}

.modal-inner h3 {
  color: var(--neon2);
  margin-bottom: 0.5rem;
}

.modal-inner p {
  color: #ccc;
}

.modal-close {
  position: absolute;
  top: 15px;
  right: 20px;
  font-size: 30px;
  color: var(--neon3);
  cursor: pointer;
}


/* Mobile Support */
@media (max-width: 768px) {
  .portfolio-image {
    height: 150px;
  }
}


.social-icons {
  display: flex;
  justify-content: center;
  gap: 2rem;
}

.social-icon {
  color: var(--neon1);
  transition: color 0.3s, transform 0.3s;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 48px;
  height: 48px;
  border-radius: 50%;
  box-shadow: 0 0 10px var(--neon1);
  cursor: pointer;
}

.social-icon:hover {
  color: var(--neon3);
  transform: scale(1.2);
  box-shadow: 0 0 20px var(--neon3);
}

.hero {
  text-align: center;
  padding: 5rem 2rem;
  /*background: linear-gradient(135deg, var(--neon1), var(--neon2), var(--neon3));*/
  background: url('https://wallpaperaccess.com/full/1640112.jpg') no-repeat center center/cover;
  color: black;
}

.hero h1 {
  font-size: 3rem;
  text-shadow: 0 0 10px var(--neon1);
}

.btn-glow {
  background: var(--neon3);
  color: black;
  padding: 0.75rem 1.5rem;
  border: none;
  border-radius: 8px;
  box-shadow: 0 0 10px var(--neon3);
  cursor: pointer;
}

.gallery {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 1rem;
  padding: 2rem;
}

.gallery img {
  width: 100%;
  border-radius: 8px;
  transition: transform 0.3s;
  cursor: pointer;
}
.gallery img:hover {
  transform: scale(1.05);
  box-shadow: 0 0 15px var(--neon1);
}

section {
  padding: 3rem 2rem;
  max-width: 1000px;
  margin: auto;
}

.testimonial-slider {
  display: flex;
  overflow-x: auto;
  gap: 2rem;
  scroll-snap-type: x mandatory;
}
.testimonial {
  flex: 0 0 100%;
  scroll-snap-align: start;
  background: #333;
  padding: 1rem;
  border-radius: 8px;
}
.contact-section {
  background: linear-gradient(135deg, #111, #1c1c1c);
  color: #fff;
  padding: 4rem 2rem;
  text-align: center;
  border-top: 2px solid var(--neon1);
  box-shadow: 0 -2px 25px var(--neon1);
}

.contact-container {
  display: flex;
  justify-content: space-between;
  gap: 3rem;
  flex-wrap: wrap;
  max-width: 1000px;
  margin: auto;
  margin-top: 2rem;
}
/* Fancy Google Font */
@import url('https://fonts.googleapis.com/css2?family=Orbitron:wght@500&display=swap');

/* Neon Animated Text Glow */
.neon-heading {
  font-family: 'Orbitron', sans-serif;
  font-size: 2.5rem;
  color: var(--neon1);
  text-shadow:
    0 0 5px var(--neon1),
    0 0 10px var(--neon2),
    0 0 20px var(--neon3),
    0 0 40px var(--neon3);
  margin-bottom: 1rem;
  animation: flicker 2s infinite;
}

/* Lightning Box Effect */
.intro-section {
  padding: 4rem 2rem;
  max-width: 900px;
  margin: auto;
  text-align: center;
}

.intro-box {
  background: rgba(10, 10, 10, 0.8);
  padding: 2.5rem;
  border-radius: 14px;
  border: 3px solid transparent;
  font-family: 'Orbitron', sans-serif;
  color: #fff;
  font-size: 1.1rem;
  line-height: 1.8;
  text-align: left;
  position: relative;
  z-index: 1;
  overflow: hidden;
  box-shadow:
    0 0 15px var(--neon1),
    inset 0 0 10px var(--neon2);
}


.contact-form,
.contact-details {
  flex: 1 1 300px;
  background: rgba(0, 0, 0, 0.8);
  padding: 2rem;
  border-radius: 12px;
  border: 2px solid var(--neon2);
  box-shadow: 0 0 20px var(--neon2);
}

.contact-form input,
.contact-form textarea,
.contact-form button {
  width: 100%;
  padding: 1rem;
  margin-bottom: 1rem;
  border-radius: 8px;
  border: none;
  background: #222;
  color: white;
  font-size: 1rem;
  box-shadow: inset 0 0 10px var(--neon1);
}

.contact-form input:focus,
.contact-form textarea:focus {
  outline: none;
  box-shadow: 0 0 10px var(--neon3);
}

.contact-form button {
  background: var(--neon3);
  color: black;
  font-weight: bold;
  cursor: pointer;
  transition: 0.3s ease;
}
.contact-form button:hover {
  box-shadow: 0 0 20px var(--neon3);
  transform: scale(1.05);
}

.contact-details h3 {
  font-size: 1.5rem;
  margin-bottom: 1rem;
  text-shadow: 0 0 10px var(--neon1);
}

.contact-details ul {
  list-style: none;
  padding: 0;
  font-size: 1.05rem;
  line-height: 1.6;
  text-align: left;
}

.contact-details li {
  margin-bottom: 0.8rem;
  padding-left: 1.5rem;
  position: relative;
}
.contact-details li::before {
  content: "⚡";
  position: absolute;
  left: 0;
  color: var(--neon2);
}
h1 {
  text-align: center;
  margin-bottom: 20px;
}
body {
  margin: 0;
  font-family: Arial, sans-serif;
  background-color: #0f0f0f;
  padding: 20px;
}

h1 {
  text-align: center;
  margin-bottom: 20px;
}

.gallery {
  display: flex;
  flex-wrap: wrap;
  gap: 15px;
  justify-content: center;
}

.gallery img {
  width: 200px;
  cursor: pointer;
  border-radius: 8px;
  transition: transform 0.2s;
}
/* Hide all images beyond the 4th initially */
.gallery img:nth-child(n+5) {
  display: none;
}

.gallery img:hover {
  transform: scale(1.05);
}

.lightbox {
  display: none;
  position: fixed;
  z-index: 1000;
  top: 0; left: 0;
  width: 100%; height: 100%;
  background-color: rgba(0,0,0,0.9);
  align-items: center;
  justify-content: center;
}

.lightbox-content {
  max-width: 90%;
  max-height: 80%;
  border-radius: 10px;
}

.close, .prev, .next {
  color: white;
  font-size: 40px;
  cursor: pointer;
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
  padding: 10px;
  user-select: none;
}

.close {
  top: 20px;
  right: 30px;
  font-size: 50px;
  transform: none;
}

.prev {
  left: 20px;
}

.next {
  right: 20px;
}

/* Mobile Responsive */
@media (max-width: 768px) {
  .contact-container {
    flex-direction: column;
  }
}

footer {
  text-align: center;
  padding: 2rem;
  background: #000;
}

#lightbox {
  position: fixed;
  top: 0; left: 0;
  width: 100%; height: 100%;
  background: rgba(0,0,0,0.9);
  display: none;
  align-items: center;
  justify-content: center;
  z-index: 2000;
}
.lightbox-content {
  max-width: 90%;
  max-height: 90%;
}
.close {
  position: absolute;
  top: 20px;
  right: 30px;
  font-size: 40px;
  color: white;
  cursor: pointer;
}

/* Glowing cursor */
.cursor {
  position: fixed;
  width: 20px;
  height: 20px;
  border: 2px solid var(--neon1);
  border-radius: 50%;
  pointer-events: none;
  z-index: 9999;
  transition: transform 0.1s;
}

/* Responsive tweaks */
@media (max-width: 768px) {
  .nav-links {
    flex-wrap: wrap;
  }
  .hero h1 {
    font-size: 2rem;
  }
}
@media (max-width: 480px) {
  .navbar {
    flex-direction: column;
    align-items: center;
  }
  .nav-links {
    gap: 0.5rem;
  }
}
