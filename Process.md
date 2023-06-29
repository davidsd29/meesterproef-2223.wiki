# Process

## Week 1

In de eerste week kregen we te horen welke case we hadden toegewezen gekregen, namelijk de Plant Swap case. Dit was een geweldige win, omdat ik persoonlijk ook graag deze case wilde doen, en veel mensen in mijn groepje waren er ook enthousiast over. Aangezien ons hele groepje dezelfde case had gekregen, maar er slechts vier mensen in een team mochten zitten, hebben we ons groepje van acht opgesplitst in twee teams van vier.

Omdat we met twee teams aan dezelfde case werkten, hebben we ervoor gekozen om alle gesprekken en contacten met de opdrachtgever gezamenlijk te houden. Op deze manier kregen beide teams dezelfde informatie en konden we aan de slag gaan.

Onze docenten raadden aan om alvast een prototype te maken op basis van de opdracht en de beschikbare informatie, zodat we meteen iets tastbaars hadden om te laten zien. Echter, wij vonden dit niet helemaal realistisch, omdat het in de praktijk ook niet altijd op die manier gaat. Daarom hebben we besloten om eerst zelf wat 'onderzoek' te doen. We wilden meer te weten komen over de "Buurtcampus Oost" en wat precies de "Plant Swap" inhield. We ontdekten dat een student al een eerste iteratie had gemaakt van de webapplicatie [Plant Swap](https://buurtcampus-oost.vercel.app/).

Na het bekijken van deze webapplicatie hebben we nagedacht over onze volgende stappen. Moesten we voortbouwen op het bestaande project of zelf een nieuw project opzetten? Uiteindelijk hebben we besloten om helemaal opnieuw te beginnen en te werken met Next.js. Dit was een uitdaging, aangezien niemand van ons eerder met Next.js had gewerkt. Sommigen hadden wel enige ervaring met React, maar niet in grote mate. We hebben ook schetsen gemaakt op papier van wat we ongeveer wilde hebben, helaas hebben we die niet bewaard.

Aan het einde van de week hadden we een gesprek met de opdrachtgever, **Mariska Gunsing**. Hieruit kregen we een duidelijk beeld van de verwachtingen, de prioriteiten van de applicatie en de gewenste stijl die gehanteerd moest worden. Dit gesprek gaf ons richting voor de verdere ontwikkeling van het project.

## Week 2

In de tweede week zijn we direct begonnen met het ontwerpen van onze applicatie. Elk teamlid heeft zijn of haar eigen ontwerpvariant gemaakt en vervolgens zijn we samengekomen om ze met elkaar te bespreken en te bepalen welke stijl we zouden hanteren. Het bleek echter niet zo eenvoudig om tot een besluit te komen, dus hebben we elementen uit de verschillende ontwerpen gecombineerd en zo een gezamenlijke stijl gecreëerd.

Tijdens de discussie over de ontwerpen hebben we openlijk onze ideeën en voorkeuren gedeeld. We hebben de sterke punten van elk ontwerp benadrukt en gekeken hoe we deze konden integreren in het uiteindelijke ontwerp. Door middel van compromissen en discussies zijn we erin geslaagd om een samenhangende en consistente stijl te ontwikkelen die de visie van ons team weerspiegelde, altans op dat moment.

<img src="https://github.com/davidsd29/meesterproef-2223/blob/main/images/process/style-overzicht.PNG" alt="Overzicht van de elementen die we uit elkaars ontwerpen hebben verzameled" width="800" height="500"/> 


Ik heb ook mijn eigen ontwerp gemaakt met behulp van de tool Figma. Buurtcampus Oost hecht veel waarde aan de gemeenschap en streeft ernaar om buurtbewoners bij elkaar te brengen. Het idee dat de stekjeskast in de bibliotheek door kinderen is gemaakt en de aanwezigheid van speelse illustraties in de toegeleverde afbeeldingen, inspireerden mij om een ontwerp te creëren dat diezelfde levendige sfeer weerspiegelde.

Met deze gedachten in mijn achterhoofd heb ik een kleurrijk en speels ontwerp gemaakt. Ik heb gebruikgemaakt van de illustraties die waren aangeleverd, omdat ik vond dat ze perfect pasten bij de brandidentiteit van Buurtcampus Oost. Mijn doel was om een ontwerp te creëren dat niet alleen visueel aantrekkelijk was, maar ook de essentie van het project en de waarden van de organisatie uitdroeg.

<img src="https://github.com/davidsd29/meesterproef-2223/blob/main/images/process/mijn-ontwerp.PNG" alt="Dit is een afbeelding van mijn ontwerp die ik had gemaakt voor de Plant Swap applicattie" width="800" height="500"/> 

In deze week zijn we ook begonnen met coderen. Stefan had de structuur al opgezet dus wij konden meteen aan de slag.
Natuurlijk moesten we vanaf scratch beginnen maar nadat we bezig waren kreeg het zijn vorm.

| Before  | After   |
|---|---|
| <img src="https://github.com/davidsd29/meesterproef-2223/blob/main/images/process/iteratie1.PNG" alt="Dit is een afbeelding van onze applicatie hoe het als eerst eruit zag" width="500" height="700"/> | <img src="https://github.com/davidsd29/meesterproef-2223/blob/main/images/process/iteratie2.PNG" alt="Dit is een afbeelding van onze homepage na de eerste set code" width="500" height="700"/> |

Ik had de taken om homepage en navigatie op me genomen. Ik heb hierbij een duidelijke richtlijn gevolgd die we als team hadden vastgesteld, zodat we een solide basis hadden om op voort te bouwen. Door deze aanpak kon ik snel reageren op eventuele nieuwe ontwerpkeuzes en deze naadloos implementeren, zonder dat ik de functionaliteit van de pagina's opnieuw hoefde te coderen.

Nadat ik mijn oorspronkelijke taken had afgerond, nam ik de verantwoordelijkheid op me voor het ontwerpen en implementeren van het formulier dat gebruikers moeten invullen voor de plant swap. Ik wilde ervoor zorgen dat het formulier modulair en herbruikbaar was, zodat het gemakkelijk kon worden geïntegreerd in andere delen van de applicatie. Daarom heb ik ervoor gekozen om kleinere componenten te creëren die specifieke functionaliteiten van het formulier vertegenwoordigen.

Door het formulier op te splitsen in kleinere componenten, kon ik de codebase overzichtelijk houden en de complexiteit verminderen. Elk component had een specifieke taak, zoals het weergeven van tekstvelden, selectievakjes, knoppen en validatie. Hierdoor kon ik gemakkelijk de functionaliteit en het uiterlijk van het formulier aanpassen zonder dat ik grote wijzigingen in andere delen van de code hoefde aan te brengen.

Hier is voorbeeld van een van de componenten die ik heb gemaakt:

``` Js

import styles from "./input.module.scss";

const FromInput = ({
	id,
	mainWrapper,
	type,
	placeholder,
	question,
	task,
	required,
	defaultValue,
	subject,
	next,
	preventDefault,

}) => {
  // Check if boolean is true or false, if true it is a sub element
  let style = mainWrapper ? styles.form__wrapper : styles.form__sub_wrapper;

	return (
		<fieldset className={style}>
			<label className={styles.form__label} htmlFor={id}>
				{question}
			</label>

			{task ? (
				<span id={id + 'Desc'} className={styles.form__description}>
					Vul hier {task}
				</span>
			) : null}

			<input
				className={styles.form__input_text}
				type={type}
				id={id}
				aria-describedby={id + 'Desc'}
				placeholder={placeholder}
				required={required}
				defaultValue={defaultValue}
				onChange={(e) => {
					if (preventDefault !== false) {
						e.preventDefault();
					}
					next(e.target, subject, value);
				}}
			/>
		</fieldset>
	);
};

export default FromInput;
```
Deze component kan je makkelijk gebruiken voor de input velden. Onze in formulier hadden we altijd een label eraan gebonden en soms een extra text regel. Die wordt alleen gebruikt als het wordt meegegeven. Dit is een voorbeel van hoe de component wordt gebruikt:

``` Js
import Input from '../../Input/Input';
import Options from '../../Input/Options';
import styles from './detail.module.scss';

const Detail = ({ subject, onFilterChange }) => {
	return (
		<details className={styles.details}>
			<summary className={styles['details--summery']}>{subject}</summary>

			{Options[subject].map((option, key) => {
				return (
					<Input
						key={key}
						type="checkbox"
						id={option}
						mainWrapper={true}
						className={styles['detail--checkbox']}
						value={option}
						subject={subject}
						next={onFilterChange}
						preventDefault={false}
						question={option}
					/>
				);
			})}
		</details>
	);
};

export default Detail;

```
In dit voorbeeld wordt de Detail-component gebruikt om een sectie weer te geven met details. Het subject dat wordt meegegeven, wordt gebruikt als de tekst voor de samenvatting van de sectie. Daarnaast wordt er een lijst van opties weergegeven binnen de sectie, die wordt verkregen vanuit het Options-object.

De Input-component wordt gebruikt voor het weergeven van een checkbox-inputveld voor elke optie. De styling wordt toegepast door de className-attributen te gebruiken en de bijbehorende SCSS-stijlen uit het styles-object op te halen.

Deze modulaire aanpak maakt het gemakkelijk om inputvelden en secties toe te voegen, en de styling is direct gekoppeld aan de component, waardoor er geen groot CSS-bestand hoeft te worden ingeladen. Dit draagt bij aan de prestaties van de applicatie.

Verder ben ik nog bezig geweest met verschillende iteraties bedenken voor onze applicatie en het ondersteunen van mijn team leden.

## Week 3

Deze week was mijn productiviteit iets lager dan gebruikelijk vanwege een cursus die ik moest volgen voor mijn werk en een toernooi dat plaatsvond in Duitsland. Ik heb mijn team ruim op tijd op de hoogte gebracht van deze verplichtingen, en gelukkig hadden zij er begrip voor en zagen ze het niet als een probleem. We hadden goede communicatie binnen het team, waardoor ik mijn afwezigheid kon plannen zonder dat het de voortgang van het project belemmerde.

Ik had wel mijn andere taak afgerond en had de taak van de planten overwie en het filteren op me genomen. Hierbij had ik een ontwerp aangeleverd gekregen en kreeg ik als tip om de [Van Gogh Site](https://www.vangoghmuseum.nl/nl/collectie?q=&Artist=Vincent%20van%20Gogh&Type=tekening,schets,schetsboek,ontwerptekening) aan te houden want daar was de inspiratie vandaan gehaald


| Filter Mobile  | Filter Desktop   |
|---|---|
| <img src="https://github.com/davidsd29/meesterproef-2223/blob/main/images/process/filter-mobile.PNG" alt="Dit is een afbeelding van de filter op een mobile scherm" width="200" height="500"/> | <img src="https://github.com/davidsd29/meesterproef-2223/blob/main/images/process/filter-desktop.PNG" alt="Dit is een afbeelding vande filter scherm op desktop" width="800" height="600"/> |


| Overview Mobile  | Overview Desktop   |
|---|---|
| <img src="https://github.com/davidsd29/meesterproef-2223/blob/main/images/process/overview-mobile.PNG" alt="Dit is een afbeelding van de overview op een mobile scherm" width="200" height="500"/> | <img src="https://github.com/davidsd29/meesterproef-2223/blob/main/images/process/overview-desktop.PNG" alt="Dit is een afbeelding van de overview scherm op desktop" width="800" height="600"/> |

Hiervan had ik een begin gemaakt. zodat ik de week erop met volle aandacht kon door bouwen.

## Week 4

Na in intensiefe toernooi ben ik weer terug en ready to go. Ik pakte mijn taak meteen weer op en begon te coderen. Ik had mijn taak opgesplit in 2 kleinere taken. Namelijk de filter en het overzicht. Ik begon met het overzicht te maken, wat best soepel ging. Pakte het ook op de zelfde manier aan door meerdere componenten te schrijven en ze allemaal bij elkaar te voegen. Ik had eerst een hele overzicht pagina gemaakt maar na een design gesprek hadden we besloten om de overzicht op de home page te zetten. Dus ik moest het even om bouwen naar een component die makkelijk in geladen kon worden.


Nadat ik de Overview-component had afgerond, begon ik aan de Filter-component. Dit bleek een uitdagende taak te zijn, omdat ik de Filter-component had onderverdeeld in twee delen: de filterHeader en het filterWindow waar alle filters werden toegepast. Ik moest ervoor zorgen dat de filtergegevens die in het filterWindow werden verzameld, werden teruggestuurd naar de hoofdcomponent Overview, waar de plantgegevens zich bevonden. Dit proces kostte me behoorlijk wat tijd, omdat ik niet volledig begreep wat ik moest doen. Gelukkig vroeg ik mijn teamgenoot om hulp, omdat ik vastliep en niet meer wist wat ik moest doen. Hij heeft me goed begeleid, maar uiteraard heeft hij niet alles voor mij gedaan. Hij zette me weer op het juiste pad en legde me uit wat er precies gebeurde. Vervolgens moest ik zelf mijn weg vinden en mijn probleem oplossen met de aangereikte informatie.


Uiteindelijk is het me gelukt om het probleem op te lossen en het is ook goed uitgepakt. Ik ben er zeker trots op dat ik het heb kunnen voltooien. Dit waren de filter componenten:

``` JS
"use client";

import { useState, useEffect, useRef } from "react";
import styles from "./filter.module.scss";
import FilterWindow from "./Window/FilterWindow";
import Image from "next/image";
import Icon from "../Icon/Icon";

const PlantFilter = ({
  plants,
  setSelectedFilters,
  setSearchQuery,
  selectedFilters,
  options,
}) => {
  const inputRef = useRef(null);
  const [collapsed, setCollapsed] = useState(false);
  const [filterCount, setFilterCount] = useState(0); // State to track the number of filters
  const removeFilters = () => {
    setSelectedFilters({}); // Clear the selected filters
    setFilterCount(0); // Reset the filter count

    const checkboxes = document.querySelectorAll('input[type="checkbox"]');
    checkboxes.forEach((checkbox) => {
      checkbox.checked = false;
    });
  };

  useEffect(() => {
    // Update the filter count whenever the selected filters change
    const count = Object.keys(setSelectedFilters).reduce((total, key) => {
      return total + setSelectedFilters[key].length;
    }, 0);
    setFilterCount(count);
  }, [setSelectedFilters]);

  const filtertoggle = collapsed
    ? "/images/icons/Close.svg"
    : "/images/icons/Arrow-down.svg";

  return (
    <section className={styles.filter}>
      <header className={styles.filter__header}>
        <form className={styles.filter__search}>
          <input
            ref={inputRef}
            type="text"
            name="search"
            id="search"
            placeholder="Zoek een stekje"
            className={styles["filter__search-input"]}
            onChange={(e) => setSearchQuery(e.target.value)}
          />
          <button
            className={styles["filter--btn"]}
            onClick={(e) => {
              e.preventDefault();
              setSearchQuery(inputRef.current.value);
            }}>
            <Icon
              className={styles["filter__search--icon"]}
              iconName={"search"}
            />
          </button>
        </form>

        <section className={styles.filter__meta}>
          <button
            className={styles["filter--btn"]}
            onClick={() => {
              setCollapsed(!collapsed);
            }}>
            <span>
              Filter (<strong>{filterCount}</strong>)
            </span>

            <Image
              src={filtertoggle}
              alt="filter button icon"
              width={12}
              height={12}
            />
          </button>

          {Object.keys(selectedFilters).length > 0 && (
            <button className={styles["filter--btn"]} onClick={removeFilters}>
              Verwijder filters
            </button>
          )}
        </section>
      </header>

      <FilterWindow
        plants={plants}
        active={collapsed}
        setSelectedFilters={setSelectedFilters}
        setFilterCount={setFilterCount}
        collapsed={setCollapsed}
        options={options}
      />
    </section>
  );
};

export default PlantFilter;

```

``` JS
import { useEffect, useRef } from "react";
import styles from "./window.module.scss";
import Detail from "../Detail/Detail";
import Image from "next/image";

const FilterWindow = ({
  plants,
  active,
  collapsed,
  setSelectedFilters,
  setFilterCount,
  options,
}) => {
  const filterMenuRef = useRef(null);

  const handleFilterChange = (checkbox, subject, value) => {
    setSelectedFilters((prevFilters) => {
      if (checkbox.checked) {
        // Add the filter to the list
        const filters = {
          ...prevFilters,
          [subject]: value
            ? [...(prevFilters[subject] || []), value]
            : prevFilters[subject].filter((item) => item !== subject),
        };

        setFilterCount(getFilterCount(filters));
        return filters;
      } else {
        // Remove the filter from the list
        const filters = {
          ...prevFilters,
          [subject]: prevFilters[subject].filter((item) => item !== value),
        };

        if (filters[subject].length === 0) {
          delete filters[subject];
        }

        setFilterCount(getFilterCount(filters));
        return filters;
      }
    });
  };

  const getFilterCount = (filters) => {
    let count = 0;
    Object.keys(filters).forEach((key) => {
      count += filters[key].length;
    });
    return count;
  };

  const handleFilterResultClick = () => {
    collapsed(false); // Close the filter window
  };

  useEffect(() => {
    filterMenuRef.current.setAttribute("aria-expanded", `${active}`);
  }, [active]);

  return (
    <section
      ref={filterMenuRef}
      className={styles.filterWindow}
      aria-expanded={false}>
      <form className={styles.filterWindow__list}>
        {options.map((option) => (
          <Detail
            key={option.name}
            options={option.optionList.optionName}
            name={option.name}
            subject={option.title}
            onFilterChange={handleFilterChange}
          />
        ))}
      </form>
      <section
        className={styles.filterWindow__result}
        onClick={handleFilterResultClick}>
        <p className={styles["filterWindow__result--amount"]}>
          <span>{plants.length}</span> resultaten bekijken
        </p>
        <Image
          src="/images/icons/Arrow-right.svg"
          alt="arrow"
          width={24}
          height={24}
        />
      </section>
    </section>
  );
};

export default FilterWindow;

```

UIt eindelijk heb ook aanpassingen in de Overview-component moeten maken. Dit is hoe het de component uiteindelijk is geworden.
``` Js

"use client";

import React, { useState, useEffect } from "react";
import styles from "./overview.module.scss";
import PlantCard from "../PlantItem/PlantItem.js";
import Filter from "../Filter/Filter.js";

const Overview = (plants) => {
  const [filteredPlants, setFilteredPlants] = useState(null);
  const [selectedFilters, setSelectedFilters] = useState({});
  const [searchQuery, setSearchQuery] = useState("");

  useEffect(() => {
    // Filter the plants based on the selected filters
    const filterResult = plants.data.filter((plant) => {
      return (
        Object.entries(selectedFilters).every(([subject, options]) => {
          // Check if the plant has at least one of the selected options
          return options.some((option) => plant[subject].includes(option));
        }) &&
        (searchQuery === "" ||
          plant.plantName.toLowerCase().includes(searchQuery.toLowerCase()))
      );
    });

    setFilteredPlants(filterResult);
  }, [plants, selectedFilters, searchQuery]);

  const usedPlants = filteredPlants || plants.data;

  return (
    <section className={styles.overview}>
      <Filter
        plants={usedPlants}
        setSelectedFilters={setSelectedFilters}
        setSearchQuery={setSearchQuery}
      />

      <section className={styles.overview__meta}>
        <p>
          <span>{usedPlants.length}</span> Groene kandidaten
        </p>
        <aside className={styles["overview__meta-legenda"]}>leganda</aside>
      </section>

      <section className={styles.overview__plants}>
        {usedPlants.length === 0 ? (
          <p>Geen planten gevonden</p>
        ) : (
          usedPlants.map((plant) => (
            <PlantCard
              key={plant.id}
              slug={plant.slug}
              name={plant.plantName}
              latin={plant.latinName}
              difficulty={plant.onderhoud}
              poisend={plant.giftig}
              image={plant.fotos[0].url}
            />
          ))
        )}
      </section>
    </section>
  );
};

export default Overview;

```

De Overview-component bevat nu een state voor de gefilterde planten, geselecteerde filters en zoekopdracht. Bij het initialiseren van de component worden de plantgegevens (plants) doorgegeven. De useEffect-hook zorgt ervoor dat de planten gefilterd worden op basis van de geselecteerde filters en zoekopdracht. De component rendert de Filter-component, toont het aantal overgebleven planten, en toont de PlantCard-componenten voor elke plant. Als er geen planten gevonden zijn, wordt er een bericht weergegeven.

Nadat ik de Overview-component had voltooid, kreeg ik een nieuw ontwerp voor het startscherm waarin de Overview-component was verwerkt. Mijn doel was om dit nieuwe ontwerp zo snel en nauwkeurig mogelijk uit te voeren, zodat het er goed uitzag voor de gebruiker. Gelukkig kon ik de reeds ontwikkelde Overview-component gemakkelijk in het nieuwe ontwerp integreren, waardoor ik tijd kon besparen en een consistente gebruikerservaring kon garanderen.

<img src="https://github.com/davidsd29/meesterproef-2223/blob/main/images/process/home-page.PNG" alt="Dit is een afbeelding van de Home page" width="800" height="500"/>

``` JS
import styles from "./page.module.scss";
import Title from "@/../components/Title/Title";
import Hero from "@/../components/Hero/Hero";
import { getDictionary } from "@/../get-dictionary";
import Overview from "@/../components/Overview/Overview";
import Layout from "../../../components/Layout/Base";
import { getData } from "../../../utils/getFormData";

export default async function Page({ params }) {
  const dictionary = await getDictionary(params.lang);
  const data = await getData(params.lang);

  return (
    <Layout locale={params.lang} dictionary={dictionary}>
      <main className={styles.page}>
        <Hero
          dictionary={dictionary.homepage}
          lang={params.lang}
          image={"/images/hero.png"}
          linkTo={`/${params.lang}/swap`}
        />
        <Title
          title={"h1"}
          modifier={"gentle-appear"}
          className={styles["page--subTitle"]}>
          {dictionary.homepage.subTitle}
        </Title>
        <Overview formInfo={data.plantforms} data={data.plants} />
      </main>
    </Layout>
  );
}

```

Doordat alles in afzonderlijke componenten is opgesplitst, is het mogelijk om een script te hebben met slechts weinig code. Dit benadrukt de efficiëntie en overzichtelijkheid van de aanpak. Elk component is verantwoordelijk voor een specifiek deel van de functionaliteit, waardoor de code modulair en gemakkelijk te begrijpen is. Bovendien maakt het gebruik van componenten het hergebruik van code mogelijk, waardoor de coderingstijd kan worden verkort.

## Week 5

De laatste week was, zoals vrijwel elke student wel herkent, een stressvolle periode vanwege de naderende DEADLINES. En in mijn geval was dat zeker het geval, vooral omdat ik tegen mezelf had gezegd dat ik niet tot het laatste moment moest wachten om dingen te doen, maar uiteindelijk merkte ik dat ik toch in die valkuil was gestapt. Er waren nog verschillende taken die ik moest voltooien, waaronder het schrijven van een groot deel van de documentatie, het refactoren van de code van onze applicatie, en het vinden van een kleurenpalet, iets wat we steeds hadden uitgesteld en nog steeds niet hadden gedaan.

Het besef dat de deadlines steeds dichterbij kwamen, zorgde voor een extra druk om alles op tijd af te krijgen. Ik moest prioriteiten stellen en mijn tijd efficiënt indelen om ervoor te zorgen dat alle taken goede manier werden afgerond. Hoewel het stressvol was, heb ik mezelf gemotiveerd om gefocust te blijven en stap voor stap vooruitgang te boeken.

Het moment van zelfreflectie bracht me ook tot het inzicht dat het belangrijk is om beter te plannen en eerder actie te ondernemen om potentiële obstakels aan te pakken

<img src="https://github.com/davidsd29/meesterproef-2223/blob/main/images/process/busy.PNG" alt="Project to do list" width="800" height="500"/> 

In deze week heb ik mij voornamelijk gericht op het refactoren van mijn code en het aanpassen van de styling om het geheel wat strakker te maken. Daarnaast heb ik het kleurenpalet geïmplementeerd en de globale CSS-script opgeruimd, aangezien het nogal rommelig was. Ik kwam veel dubbele eigenschappen tegen of meerdere regels met dezelfde waarden. Neem zelf maar even een kijkje:

``` css

:root {
  --page-padding: 1rem;
  --XXS-spacer: 4px;
  --XS-spacer: 8px;
  --S-spacer: 16px;
  --M-spacer: 24px;
  --L-spacer: 32px;
  --XL-spacer: 40px;
  --XXL-spacer: 48px;
  --XXXL-spacer: 56px;

  --background-light: #e1edd4;
  --color-text: #2f1202; /* titles */

  --header-color: #07060f;

  --primary-text-color: #212121;
  --secondary-text-color: #ffffff;
  --tertiary-text-color: #777777;
  --quaternary-text-color: #186300;

  --wireframe-background-color: #e9e9e9;
  --wireframe-btn-background-color: #acacac;

  --plant-based-background-color: white;

  --color-bg: #e1edd4;
  --text-color: #000000;
  --color-orange: #f36621;
  --color-green: #29593f;
  --color-green-light: color-mix(in srgb, var(--color-green) 60%, transparent);

  --color-black: #000000;
  --color-white: #f1f1f1;
  --color-black: var(--text-color);

  --color-grey: #d8dfec;
  --color-dark-grey: #8c96a8; /* change every --color-dark-grey to --color-grey-dark */
  --color-grey-dark: #8c96a8;
  --color-grey-darker: #1f1d18;

  --color-blue: #0096ff;
  --color-blue-dark: color-mix(
    in srgb,
    var(--color-blue) 80%,
    var(--color-black)
  );
  --color-blue-darker: #023f6a;
  --color-blue-light: color-mix(in srgb, var(--color-blue) 70%, transparent);
  --color-blue-lighter: #a3daff;

  --max-width: 1440px;
  --pill-border-radius: 99px;
  --border-radius: 8px;
  --font-mono: ui-monospace, Menlo, Monaco, "Cascadia Mono", "Segoe UI Mono",
    "Roboto Mono", "Oxygen Mono", "Ubuntu Monospace", "Source Code Pro",
    "Fira Mono", "Droid Sans Mono", "Courier New", monospace;

  --pill-border-radius: 99px;
  --border-radius: 12px;
  --font-mono: ui-monospace, Menlo, Monaco, "Cascadia Mono", "Segoe UI Mono",
    "Roboto Mono", "Oxygen Mono", "Ubuntu Monospace", "Source Code Pro",
    "Fira Mono", "Droid Sans Mono", "Courier New", monospace;

  --foreground-rgb: 0, 0, 0;
  --background-start-rgb: 214, 219, 220;
  --background-end-rgb: 255, 255, 255;

  --primary-glow: conic-gradient(
    from 180deg at 50% 50%,
    #16abff33 0deg,
    #0885ff33 55deg,
    #54d6ff33 120deg,
    #0071ff33 160deg,
    transparent 360deg
  );
  --secondary-glow: radial-gradient(
    rgba(255, 255, 255, 1),
    rgba(255, 255, 255, 0)
  );

  --tile-start-rgb: 239, 245, 249;
  --tile-end-rgb: 228, 232, 233;
  --tile-border: conic-gradient(
    #00000080,
    #00000040,
    #00000030,
    #00000020,
    #00000010,
    #00000010,
    #00000080
  );

  --button-color: #000000;

  --header-height: 52px;
  --column-count: 1;
  --transition-settings: 200ms ease-in-out;
}

@media (prefers-color-scheme: dark) {
  :root {
    --foreground-rgb: 255, 255, 255;
    --text-color: #000;
    --primary-glow: radial-gradient(rgba(1, 65, 255, 0.4), rgba(1, 65, 255, 0));
    --secondary-glow: linear-gradient(
      to bottom right,
      rgba(1, 65, 255, 0),
      rgba(1, 65, 255, 0),
      rgba(1, 65, 255, 0.3)
    );

    --tile-start-rgb: 2, 13, 46;
    --tile-end-rgb: 2, 5, 19;
    --tile-border: conic-gradient(
      #ffffff80,
      #ffffff40,
      #ffffff30,
      #ffffff20,
      #ffffff10,
      #ffffff10,
      #ffffff80
    );

    --callout-rgb: 20, 20, 20;
    --callout-border-rgb: 108, 108, 108;
    --card-rgb: 100, 100, 100;
    --card-border-rgb: 200, 200, 200;

    --button-color: #000000;
  }
}

* {
  box-sizing: border-box;
  padding: 0;
  margin: 0;
}

/* html, */
/* body { */
/* max-width: 100vw; */
/* overflow-x: hidden; */
/* } */

body {
  color: rgb(var(--color-bg));
  /* background-color: #afc999; */
  background-color: var(--background-light);
  /* transition: 1s; */
  /* min-height: 100dvh; */
}

body:has([aria-expanded="true"]) {
  overflow: hidden;
  height: 100vh;
  transition: 1s;
}

a {
  color: inherit;
  text-decoration: none;
}

ul {
  list-style: none;
}

@media (prefers-color-scheme: dark) {
  html {
    color-scheme: dark;
  }
}

/* Mobile */
@media (min-width: 22em) {
  :root {
    --column-count: 2;
  }
}

/* Mobile */
@media (min-width: 44em) {
  :root {
    --column-count: 2;
    --header-height: 70px;
    --page-padding: 2rem;
  }
}

@media (min-width: 70em) {
  :root {
    --page-padding: 6rem;
  }
}

```