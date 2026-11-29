# Compact academic layout

The navigation precedes the banner and stays at the top of the viewport during scrolling. It uses the same solid canvas as the page.

Reference: [Owlstown Argyle preview](https://www.owlstown.com/themes) and [sidebar contact layout](https://www.owlstown.com/pages/3154-contact-info-block). The implementation uses the structural ideas of a photographic banner and a profile beside the homepage content, without copying theme source or demo content.

The personal pages share `assets/css/academic-layout.css`, with ordinary navigation, 32px section padding and 24px heading separation. The current night-sky banner uses responsive enhanced WebP images with `assets/images/site-banner.jpg` as the fallback. Interior pages use a hand-aligned shorter crop; the homepage uses a full-screen introduction. See [banner and introduction behavior](banner-introduction.md) for dimensions, crop placement and motion accessibility.

The homepage profile and contact links are static HTML. Above 700px the profile sits to the left of the introduction and research content. On smaller screens it precedes that content. The profile name is the page H1 and uses the shared display size. Research diagrams and their keyboard controls remain available.

The personal-site palette is defined in `assets/css/style.css`. The canvas is `#070707`, panels are `#2C3238`, primary text is `#F0F4F7`, secondary text is `#8F9196`, and emphasis is `#7D7DA1`. Text links and critical labels use `#520C0C` on a lighter backing. Navigation and action links use the same burgundy as their surface. Hover and keyboard focus use `#8F9196`. Editorial lists use burgundy em dashes. Institutional UN workspaces have their own presentation.

Regression coverage checks the banner, profile placement, image loading, static contact links, narrow-screen overflow and no-JavaScript behavior, alongside the existing typography, spacing, CV and interactive-figure checks.
