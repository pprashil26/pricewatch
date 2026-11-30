LIFE PRICE WATCH V1.0 - INITIAL BUILD

DEPLOYMENT
Upload these files and folders together to the root of a GitHub Pages repository:
- index.html
- manifest.webmanifest
- service-worker.js
- icons/

Important: test on HTTPS (GitHub Pages) or localhost. PWA install and service workers do not operate from a normal file:// URL.

STORAGE
Data is stored locally in IndexedDB: LifePriceWatchDB version 1.
Use Settings > Export Backup regularly. Restore validates the SHA-256 checksum before importing.

GITHUB COMMIT SUMMARY
Life Price Watch V1.0 initial local-first PWA with compact price history, seller/delivery/discount/warranty/availability details, Review marking, mobile safe-area fixed editors, IndexedDB storage, checksummed JSON backup/restore, offline service worker and complete PWA icons.
