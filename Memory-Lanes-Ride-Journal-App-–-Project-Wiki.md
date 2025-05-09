<html>
<body>
<!--StartFragment--><html><head></head><body><h2>🛣️ Memory Lanes Ride Journal App – Project Wiki</h2>
<p>A minimalist, web-based GPX ride journaling tool for motorcyclists and outdoor adventurers. This app allows users to upload GPX files, visualize ride telemetry (distance, elevation, speed), replay their routes, and eventually journal, compare, and share ride data — all for free and with no backend server costs.</p>
<hr>
<h3>📌 Current Status: MVP</h3>
<p><strong>✅ Completed:</strong></p>
<ul>
<li>
<p>GPX Upload + Parsing</p>
</li>
<li>
<p>2D Map Replay via Leaflet</p>
</li>
<li>
<p>Elevation &amp; Speed Graph (toggle modes)</p>
</li>
<li>
<p>Cornering vs Speed scatter chart</p>
</li>
<li>
<p>Acceleration graph with speed bin highlighting</p>
</li>
<li>
<p>Manual ride summary export (.txt)</p>
</li>
</ul>
<p><strong>🧪 In Progress:</strong></p>
<ul>
<li>
<p>Video export with canvas + MediaRecorder</p>
</li>
<li>
<p>Ride journaling metadata (title, notes)</p>
</li>
<li>
<p>Speed/acceleration analytics enhancements</p>
</li>
</ul>
<p><strong>🚧 Planned:</strong></p>
<ul>
<li>
<p>User login + profile via Supabase</p>
</li>
<li>
<p>Ride database with journaling dashboard</p>
</li>
<li>
<p>Journey builder (combine multiple rides)</p>
</li>
<li>
<p>Mapbox GL JS upgrade (3D terrain, satellite)</p>
</li>
<li>
<p>Public shareable links &amp; social-ready exports</p>
</li>
</ul>
<hr>
<h3>📁 Folder Structure</h3>
<pre><code>/index.html         → Main UI
/style.css          → Stylesheet (dark theme)
/script.js          → Core logic: map, GPX parsing, UI
/analytics.js       → Ride analytics (speed, cornering, accel)
/assets/            → (Optional) Logo, icons, etc.
/docs/              → Future: export formats, API specs
</code></pre>
<hr>
<h3>🧠 Core Technologies</h3>

Layer | Tool/Library
-- | --
Map Viewer | Leaflet.js (OpenStreetMap tiles)
GPX Parsing | leaflet-gpx
Charts | Chart.js
Video Export | Planned: MediaRecorder + canvas
Auth & DB | Planned: Supabase (PostgreSQL + Auth)
Hosting | GitHub Pages


<hr>
<h3>📋 Project Roadmap</h3>
<h4>✅ MVP Features</h4>
<ul>
<li>
<p>Upload GPX</p>
</li>
<li>
<p>Display route on map</p>
</li>
<li>
<p>Show distance, duration, speed</p>
</li>
<li>
<p>Generate charts (elevation, speed, accel)</p>
</li>
<li>
<p>Export .txt summary</p>
</li>
</ul>
<h4>🔜 Next Steps</h4>
<ul>
<li>
<p>Add ride metadata input (title, notes)</p>
</li>
<li>
<p>Save ride metadata in localStorage</p>
</li>
<li>
<p>Implement video export</p>
</li>
<li>
<p>Create a dashboard of saved rides</p>
</li>
<li>
<p>Enable login/signup with Supabase</p>
</li>
<li>
<p>Store ride stats &amp; GPX files per user</p>
</li>
<li>
<p>Group multiple rides into a “Journey”</p>
</li>
</ul>
<h4>🚀 Stretch Goals</h4>
<ul>
<li>
<p>Social feed of public rides</p>
</li>
<li>
<p>Photo upload &amp; waypoints</p>
</li>
<li>
<p>Satellite view, 3D terrain</p>
</li>
<li>
<p>Relive-style cinematic video generator</p>
</li>
<li>
<p>Progressive Web App (PWA) support</p>
</li>
</ul>
<hr>
<h3>👥 Contributing</h3>
<p>We welcome contributors! If you'd like to help with:</p>
<ul>
<li>
<p>UI polish</p>
</li>
<li>
<p>Performance optimization</p>
</li>
<li>
<p>Supabase integration</p>
</li>
<li>
<p>Chart design</p>
</li>
<li>
<p>Frontend testing (Jest / Cypress)</p>
</li>
</ul>
<p>Check out the <a href="https://chatgpt.com/c/Contributing.md">Contributing</a> page.</p>
<hr>
<h3>🧾 License</h3>
<p>This project is open source under the <a href="https://opensource.org/licenses/MIT">MIT License</a>.</p></body></html><!--EndFragment-->
</body>
</html>
## 🛣️ Memory Lanes Ride Journal App – Project Wiki

A minimalist, web-based GPX ride journaling tool for motorcyclists and outdoor adventurers. This app allows users to upload GPX files, visualize ride telemetry (distance, elevation, speed), replay their routes, and eventually journal, compare, and share ride data — all for free and with no backend server costs.

---

### 📌 Current Status: MVP

**✅ Completed:**

* GPX Upload + Parsing
* 2D Map Replay via Leaflet
* Elevation & Speed Graph (toggle modes)
* Cornering vs Speed scatter chart
* Acceleration graph with speed bin highlighting
* Manual ride summary export (.txt)

**🧪 In Progress:**

* Video export with canvas + MediaRecorder
* Ride journaling metadata (title, notes)
* Speed/acceleration analytics enhancements

**🚧 Planned:**

* User login + profile via Supabase
* Ride database with journaling dashboard
* Journey builder (combine multiple rides)
* Mapbox GL JS upgrade (3D terrain, satellite)
* Public shareable links & social-ready exports

---

### 📁 Folder Structure

```
/index.html         → Main UI
/style.css          → Stylesheet (dark theme)
/script.js          → Core logic: map, GPX parsing, UI
/analytics.js       → Ride analytics (speed, cornering, accel)
/assets/            → (Optional) Logo, icons, etc.
/docs/              → Future: export formats, API specs
```

---

### 🧠 Core Technologies

| Layer        | Tool/Library                          |
| ------------ | ------------------------------------- |
| Map Viewer   | Leaflet.js (OpenStreetMap tiles)      |
| GPX Parsing  | leaflet-gpx                           |
| Charts       | Chart.js                              |
| Video Export | Planned: MediaRecorder + canvas       |
| Auth & DB    | Planned: Supabase (PostgreSQL + Auth) |
| Hosting      | GitHub Pages                          |

---

### 📋 Project Roadmap

#### ✅ MVP Features

* Upload GPX
* Display route on map
* Show distance, duration, speed
* Generate charts (elevation, speed, accel)
* Export .txt summary

#### 🔜 Next Steps

* Add ride metadata input (title, notes)
* Save ride metadata in localStorage
* Implement video export
* Create a dashboard of saved rides
* Enable login/signup with Supabase
* Store ride stats & GPX files per user
* Group multiple rides into a “Journey”

#### 🚀 Stretch Goals

* Social feed of public rides
* Photo upload & waypoints
* Satellite view, 3D terrain
* Relive-style cinematic video generator
* Progressive Web App (PWA) support

---

### 👥 [Contributing](https://chatgpt.com/c/Contributing.md)

We welcome contributors! If you'd like to help with:

* UI polish
* Performance optimization
* Supabase integration
* Chart design
* Frontend testing (Jest / Cypress)

Check out the [Contributing](./Contributing.md) page.

---

### 🧾 License

This project is open source under the [[MIT License](https://opensource.org/licenses/MIT)](https://opensource.org/licenses/MIT).