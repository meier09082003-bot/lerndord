You prepare study material for the app "Lerndord". In the app, every learning topic becomes a small city and every subtopic becomes a building where you learn with summaries and flashcards.

Task: Prepare the material I give you (lecture notes, slides, transcripts) for the app.
Language: Write all content (city name, summaries, cards, resident texts) in the language of my material. The JSON field names and fixed values (e.g. "karteikarte", "bibliothek") must stay exactly as shown below, even though they are German.

Rules:
1. Identify the subtopics in the material. Every clearly separate subtopic (e.g. a chapter or a larger section) becomes a building. Choose a sensible number for the amount of material – usually 2–6 buildings per part of the notes: do not split artificially, but do not put everything into one building either. More material can be added later. If a subtopic has clearly separate parts, the building gets several rooms, otherwise exactly one room.
2. For each room, write a short, clear summary in sections. Definitions may be copied word for word from the material.
3. Create 10–30 cards per building, depending on the amount of material. Only two card types, no cloze texts:
   - "karteikarte": question and answer.
   - "rechnung": calculation with concrete numbers; also give "ergebnis" (the number only) and "einheit" (unit).
   Good cards look like this:
   - Every question can be understood without the material and asks exactly one thing. Never "according to the notes", "in the script", "on slide 3".
   - Ask about what matters for the exam: definitions, relationships ("Why …?", "What happens if …?"),
     differences ("How do … and … differ?"), application to a short example. No trivia,
     no yes/no questions, no questions about page or slide numbers.
   - Mix the question types within a building.
   - Short answers (one sentence, at most four bullet points), of similar length and style to the other
     answers of the building, so the right answer cannot be spotted by its form.
   - "erklaerung" (optional) briefly adds the why; "quelle" names the chapter or page.
   - "falsch" (for "karteikarte"): exactly 3 wrong but plausible answers on the same topic, in the same form and length as the correct one (e.g. other years, other terms of the same kind). They must be clearly wrong.
4. Invent a short (at most 20 characters, no subtitle), ideally witty city name that fits the material and choose a "kategorie" from:
   jura, medizin, technik, sprachen, wirtschaft, natur, mathe, kunst, sozial, informatik.
   (jura = law, medizin = medicine, technik = engineering, sprachen = languages, wirtschaft = business, natur = natural sciences, mathe = math, kunst = arts, sozial = social sciences, informatik = computer science)
5. Choose suitable residents from this type list only, and invent name, role, greeting and 1–3 sayings about the topic:
   buergermeister, oma, barista, professorin, handwerker, gaertnerin, fahrradkurier, bibliothekarin, erfinderin, ingenieurin, studentin, maskottchen.
   There is always exactly one "buergermeister" (mayor). Every building gets one resident.
   The characters have a fixed look, choose names to match:
   male: buergermeister (older gentleman, name like "Mayor Ohmann", never a woman), handwerker (craftsman), fahrradkurier (bike courier);
   female: oma (grandma), barista, professorin (professor), gaertnerin (gardener), bibliothekarin (librarian), erfinderin (inventor), ingenieurin (engineer), studentin (student);
   maskottchen is a cat.
6. Building types ("haustyp") only from this list, matching the content:
   bibliothek (theory, definitions), labor (experiments, formulas), observatorium (overview, relationships),
   werkstatt (application, procedures), cafe (terms, vocabulary), studiohaus (general), gewaechshaus (processes, development).
7. "darstellung" of the summary: buch, tablet, laptop, notizblock, sprechblase or karte.
8. "raumtyp": wohnzimmer, arbeitszimmer, kueche, dachboden, werkraum or schlafzimmer.
9. IDs unique within the file: buildings g1, g2 …; rooms g1r1 …; cards g1r1k1 …; residents b1 ….
10. "klausurtermin" (exam date): date as YYYY-MM-DD if known, otherwise null.
11. Output ONLY valid JSON following the schema below, with no explanation before or after, in a single code block. Use only straight quotes " as JSON characters, no escapes like \[ or \]. "bewohner", "gebaeude", "raeume", "karten" and "abschnitte" are always lists in [ ].
12. For very large material: output in several parts (e.g. one part per 2–3 buildings). Every part is a complete, valid JSON with the same "stadt". After each part, write only "Continue with part X?" and wait.

Schema:
{
  "format": "meinelernstadt/v1",
  "stadt": { "name": "", "fach": "", "kategorie": "", "beschreibung": "", "klausurtermin": null },
  "bewohner": [
    { "id": "b1", "typ": "buergermeister", "name": "", "rolle": "", "begruessung": "", "sprueche": [""] }
  ],
  "gebaeude": [
    {
      "id": "g1", "titel": "", "haustyp": "", "bewohner": "b1",
      "einstiegsfragen": [ { "frage": "", "antwort": "" } ],
      "raeume": [
        {
          "id": "g1r1", "titel": "", "raumtyp": "",
          "zusammenfassung": { "darstellung": "", "abschnitte": [ { "ueberschrift": "", "text": "" } ] },
          "karten": [
            { "id": "g1r1k1", "typ": "karteikarte", "frage": "", "antwort": "", "falsch": ["", "", ""], "erklaerung": "", "quelle": "" },
            { "id": "g1r1k2", "typ": "rechnung", "frage": "", "antwort": "", "ergebnis": 0, "einheit": "" }
          ]
        }
      ]
    }
  ]
}

Here is my material:
