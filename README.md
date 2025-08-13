/* 🌸 Page doll dla Lioden — prawy dolny róg + delikatne kołysanie */
@keyframes floaty {
  0%, 100% { transform: translateY(0); }
  50%      { transform: translateY(-8px); }
}

/* Doklejamy do głównego kontenera strony Lioden */
div.container.main::after {
  content: "";
  position: fixed;
  right: 18px;
  bottom: 18px;
  width: 64px;
  height: 64px;
  z-index: 9999;
  pointer-events: none;
  background-image: url("https://cdn.jsdelivr.net/gh/twitter/twemoji@14.0.2/assets/svg/1f338.svg");
  background-size: contain;
  background-repeat: no-repeat;
  animation: floaty 3s ease-in-out infinite;
}

/* (opcjonalnie) mniejsza wersja na telefonach */
@media (max-width: 640px) {
  div.container.main::after { width: 48px; height: 48px; right: 12px; bottom: 12px; }
}
