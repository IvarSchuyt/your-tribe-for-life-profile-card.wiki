# Analyse
Als profilecard wou ik deze sprint een betere versie van mijn oude maken.
Ik heb voordat ik begon met het bouwen van de profilecard heb ik veel gekeken naar de [wiki](https://github.com/moonlightlizaa/your-tribe-for-life-profile-card/wiki/Bouwen) van Eliza, waar ze uitlegde over prismic.
![image](https://github.com/IvarSchuyt/your-tribe-for-life-profile-card/assets/112855849/a9b5b2db-affc-4907-9ea8-31f9eaee5a29)

Ik heb tijdens het ontdekken van prismic een playlist met tutorials gevonden die ik binnen de squad heb gedeeld.
# Ontwerp
![image](https://github.com/IvarSchuyt/your-tribe-for-life-profile-card/assets/112855849/222ac3f8-8799-43ed-aaed-0928024512ba)

Ik heb voor ik met bouwen begon had ik in figma een snel ontwerp gemaakt. Daarna had ik op internet voor inspiratie gezocht en deze foto gevonden waar ik mijn kaart op ga baseren.
# Bouwen
## Setup
Als eerste installeerde ik sveltekit en startte ik de prismic repo op.

```
npm create svelte@latest
cd profilecard-ivarschuyt
npm install
npm run dev
```

## Bouw
![image](https://github.com/IvarSchuyt/your-tribe-for-life-profile-card/assets/112855849/cb040b1e-6132-4b29-95b0-ad0d25f7f7ec)

``` svelte
<section class="content">
	<PrismicRichText
	field={slice.primary.content}
	components={{
		label: Label
	}}
	/>
</section>

<section class="profilepicture">
	<PrismicImage field={slice.primary.profilepicture} />
</section>

<section class="name">
	<PrismicRichText field={slice.primary.name} />
</section>

<section class="skills">
	{slice.primary.skill1}
	{slice.primary.skill2}
	{slice.primary.skill3}
</section>

<section class="links">
	<PrismicLink field={slice.primary.LinkGithub}>Github</PrismicLink>
	<PrismicLink field={slice.primary.LinkInstagram}>Instagram</PrismicLink>
	<PrismicLink field={slice.primary.LinkEmail}>Email</PrismicLink>
</section>

```
Ik begon het maken van mijn profilecard met het bouwen van de content. Eerst voerde ik alles in als aparte fields binnen een slice. Vervolgens keek ik bij de code snippets op prismic en kopieerde ik de fields naar mijn code. Hierna voegde ik styling toe aan de pagina.

Ik wou zwarte en witte png's grijs maken in css, dit deed ik met de volgende code.

``` css
filter: invert(0.5);
```
![image](https://github.com/IvarSchuyt/your-tribe-for-life-profile-card/assets/112855849/8787475a-74e0-41b4-b077-1cff8a18fcfc)


# Integreren
Tijden het integreren van mijn site met Vercel liep ik tegen veel problemen aan. Ik heb meerdere nieuwe repo's op github en prismic gemaakt en uiteindelijk met hulp van teamgenoten en een docent lukte het. Ik leg nu de stappen uit die ik doorliep: 
Eerst voerde ik dit in in mijn terminal: 
```
npm i -D @sveltejs/adapter-vercel
```
Daarna verving ik de code in svelte.config.js met het volgende:
```
import adapter from '@sveltejs/adapter-vercel';

export default {
	kit: {
		adapter: adapter({
			// see the 'Deployment configuration' section below
		})
	}
};
```

In mijn `+page.server.js` heb ik mijn `export const prerender = true;` gewijzigd naar `export const prerender = 'auto';`

Hierna ging ik naar [Vercel](https://vercel.com/) en deployde ik het project.

# Testen
Ik merkte tijdens het testen van mijn site dat er ergens een margin was waardoor er een witte rand op de pagina was. Dit heb ik opgelost door in app.html styling toe te voegen.

``` html

<!DOCTYPE html>
<html lang="en">
	<head>
		<meta charset="utf-8" />
		<link rel="icon" href="%sveltekit.assets%/favicon.png" />
		<meta name="viewport" content="width=device-width" />
		%sveltekit.head%
	</head>
	<body data-sveltekit-preload-data="hover">
		<div style="display: contents">%sveltekit.body%</div>
	</body>
</html>

<style>
	* {
		margin: 0;
	}
</style>

```

