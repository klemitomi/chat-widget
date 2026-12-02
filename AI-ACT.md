# AI Act megfelelőségi napló – KlementForge chat-widget

## 2026-12-02 – Art. 50 ellenőrzés (dec. 2-i jelölési határidő)
- Modell (chat): claude-haiku-4-5-20251001 (server.js:159) – nem a kivezetett Sonnet 4.5
- Mintavétel: temperature / top_p / top_k nincs beállítva → alapérték (a Claude szöveg-vízjel így működik)
- AI-tájékoztatás (Art. 50(1)): gomb felirata (widget.js:95), fejléc (widget.js:115), nyitóüzenet (widget.js:159)
- Egyéb modellek: demók és látványterv-generátor claude-sonnet-5, szakma-ellenőrzés (TRADE_CHECK_MODEL) és hívásjelentés claude-haiku-4-5
- Teendő: a telefonos asszisztens (Nikoletta) első mondata mondja ki, hogy AI
- Ellenőrizte: Klement Tamás
