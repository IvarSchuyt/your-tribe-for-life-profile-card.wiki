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

# Integreren
# Testen