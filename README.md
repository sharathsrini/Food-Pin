<p align="center"><img src="assets/banner.svg" width="100%" alt="FoodPin: A restaurant diary for iPhone with maps, reviews and Core Data"></p>

An iPhone app for keeping a list of restaurants you love. Each place has a photo, address, type and your rating; you can see it on a map, write a review, and add new places with your own photos.

<table>
<tr><td width="25%" align="center"><img src="cafedeadend.imageset/cafedeadend.jpg" width="100%" alt="Cafe Deadend"><br><sub>Cafe Deadend</sub></td><td width="25%" align="center"><img src="barrafina.imageset/barrafina.jpg" width="100%" alt="Barrafina"><br><sub>Barrafina</sub></td><td width="25%" align="center"><img src="bourkestreetbakery.imageset/bourkestreetbakery.jpg" width="100%" alt="Bourke Street Bakery"><br><sub>Bourke Street Bakery</sub></td><td width="25%" align="center"><img src="cafelore.imageset/cafelore.jpg" width="100%" alt="Cafe Lore"><br><sub>Cafe Lore</sub></td></tr>
</table>

### Screens

```mermaid
flowchart LR
    W["Walkthrough<br/>first launch"] --> L["Restaurant list<br/>swipe to share or delete"]
    L --> D["Detail<br/>photo · info · map"]
    D --> M["Full map<br/>MapKit"]
    D --> R["Review<br/>rate the visit"]
    L --> A["Add restaurant<br/>photo from camera or library"]
    L --> X["Discover · About"]
```

| Feature | How |
|---|---|
| Storage | Core Data model `Restaurant` |
| Maps | MapKit with geocoded addresses |
| Languages | English, German and Traditional Chinese |
| Onboarding | `UIPageViewController` walkthrough |

### Run it

Open the project in Xcode and run it on the simulator. Built while learning iOS development.

---

<sub>By <a href="https://github.com/sharathsrini">Sharath Srinivasan</a> · more work at <a href="https://sharathsrini.github.io">sharathsrini.github.io</a></sub>
