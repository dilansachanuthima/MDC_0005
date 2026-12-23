.music-hero {
  text-align: center;
  padding: 2.75rem 1.5rem 2.25rem;
  background: var(--glass);
  backdrop-filter: blur(14px);
  border: 1px solid var(--border);
  border-radius: 28px;
  box-shadow: 0 20px 50px rgba(20, 17, 36, 0.12);
}

.equalizer {
  display: flex;
  justify-content: center;
  align-items: flex-end;
  gap: 0.4rem;
  height: 64px;
  margin-top: 1.25rem;
}

.equalizer span {
  width: 10px;
  height: 16px;
  border-radius: 999px;
  background: linear-gradient(180deg, #ff2a85, #ff8a00, #00b4d8);
  opacity: 0.45;
  transform-origin: bottom;
  transition: opacity 0.25s ease;
}

.equalizer.is-playing span {
  opacity: 1;
  animation: eq-bounce 0.9s ease-in-out infinite alternate;
}

.equalizer.is-playing span:nth-child(2n) {
  animation-duration: 0.65s;
}

.equalizer.is-playing span:nth-child(3n) {
  animation-duration: 1.1s;
}

.equalizer.is-playing span:nth-child(4n) {
  animation-duration: 0.8s;
}

@keyframes eq-bounce {
  0% {
    height: 14px;
  }
  50% {
    height: 62px;
  }
  100% {
    height: 24px;
  }
}

.playlist {
  display: grid;
  gap: 1rem;
  margin-top: 1.5rem;
}

.track-card {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  align-items: center;
  gap: 1rem;
  background: var(--glass);
  backdrop-filter: blur(12px);
  border: 1px solid var(--border);
  border-left: 6px solid transparent;
  border-radius: 22px;
  padding: 1.2rem 1.4rem;
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.track-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 14px 30px rgba(20, 17, 36, 0.1);
}

.track-card.accent-pink {
  border-left-color: #ff2a85;
}

.track-card.accent-cyan {
  border-left-color: #0096c7;
}

.track-card.accent-amber {
  border-left-color: #f59e0b;
}

.track-tag {
  font-size: 0.78rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.06em;
  color: var(--muted);
}

.track-meta h2 {
  margin: 0.2rem 0;
  font-size: 1.2rem;
}

.track-meta p {
  margin: 0;
  color: var(--muted);
}

.track-card audio {
  flex: 1 1 260px;
  max-width: 420px;
}

@media (prefers-reduced-motion: reduce) {
  .equalizer.is-playing span {
    animation: none;
    height: 36px;
  }
}
