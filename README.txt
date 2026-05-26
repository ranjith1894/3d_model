Run steps:

1. Extract this ZIP.
2. Open terminal/cmd inside this folder.
3. Run:
   python -m http.server 8000

   Or on Windows, double-click start_server.bat.

4. Open:
   http://localhost:8000/index.html

Do not open index.html directly with file:///.

If it still fails:
- Check internet access because Three.js is loaded from CDN.
- Open browser DevTools > Console and Network.
- Confirm these files return 200:
  http://localhost:8000/models/suv.glb
  http://localhost:8000/models/sedan.glb
