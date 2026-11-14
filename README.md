# Serenity Villa

Source of the virtual tour published at <https://serenity.weaveward.com/>.

This repository is the complete, self-contained order behind that site. It is written by the
StayLens provisioner; every commit is one snapshot of the tour as it was published.

- `tour.json`: the tour configuration (scenes, links between them, hotspots, branding and
  contact details). Scene sources and the logo are paths relative to `media/`.
- `media/`: the source images of the scenes and the logo, as delivered.

## Rebuilding the site

The site is static and is generated from these two inputs alone:

1. Check out this repository.
2. Load `tour.json` as a StayLens `TourConfig` and run the site builder
   (`staylens.tour.build.build_site`) with `media/` as the media root. It reprojects the
   images, writes the viewer and produces a directory with `index.html` and `tour.json`.
3. Publish that directory as `sites/serenity/` in the edge Worker's deploy directory and
   deploy the Worker.

Tour id: `719b68fe-2758-4a32-af9c-fb2cd7bd5610`
