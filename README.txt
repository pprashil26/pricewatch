LIFE PRICE WATCH V1.0.4 - WISHLIST STATUS CANDIDATE

BASELINE
Built directly from locked V1.0.3 share-preview package.

NEW
- Watching, Wishlist and Purchased item statuses
- Existing V1.0.3 items safely normalise to Watching
- Wishlist items can be saved without a price
- Start Watching transition requires and atomically saves a genuine price
- Purchased items retain price history, seller and warranty details
- Status, Type, Review, Search and Archive filters work together
- Item metadata edits no longer create duplicate price-history entries

PRESERVED
- LifePriceWatchDB version 1
- Backup type life-price-watch-backup and format version 1
- Existing item, Type, Review, archive and price-history data
- Mobile-safe fixed editors and 16px form controls
- PWA manifest, icons, offline strategy and WhatsApp share preview

DEPLOYMENT
Replace all repository files with this complete package. Existing browser data is preserved. Export a backup before deployment as normal.

GITHUB COMMIT SUMMARY
Life Price Watch V1.0.4 adds compact Watching, Wishlist and Purchased status views. Wishlist items can be captured without a price, legacy V1.0.3 items safely default to Watching, status changes preserve complete history, and item-only edits no longer create false price records. The release retains LifePriceWatchDB version 1, Backup Format version 1, Type and Review filtering, Archive, mobile-safe editors, PWA assets, offline operation and the V1.0.3 WhatsApp share preview.
