# కవిత్రయము వారి రచనలు - రసాభాస పరిశీలనము — Part 5 Analysis
**Source file:** kavaitarayamau-vaaarai-racanalau-rasaabhaasa-parisilanamau-part5.md (Lines 16001-20000 of 20530, Part 5 of 6)
**Author of thesis:** Dr. T. G. Krishnarao (Tarigoppula Gopalakrishna Rao)
**Publisher:** Andhra University, 2005
**Focus of this part:** Harivamsa Purva Bhaga & Vishnu Parva continued — Veeraabhaasa, Bhayaanakaabhaasa, Raudraabhaasa clusters; Adhika Paatha comparison with Bhandarkar critical edition.

---

## 1. Original OCR Text

**Scope note:** 4022 lines, ~ 158k chars. Highly technical literary-critical Telugu prose with extensive quotations from Errana's Harivamsa (Telugu) and critical Sanskrit Harivamsa (Bhandarkar). OCR quality is medium-poor: Telugu vattu errors frequent, Sanskrit slokas in Devanagari transliterated into Telugu OCR become gibberish, page numbers (316-386) intrude.

**Unreadable / noise stretches:**
- Lines 1-20 opening: Sanskrit quote “యథోక్షం ముముదో త్యత (వీయాలిః నవా దానవా” – actually Bhandarkar adhika patha sloka misread, brackets broken.
- Footnotes like `42, హరి॥-(సం) 11- విష్ణుపర్వ ॥- 61 అధ్య్యా!!- 14 నుండి 1/ పంక్తులు -అధిక పారము 26-` – footnote numbering garbled, repeatedly `భం! సం॥ హరి॥అను!!` = Bhandarkar Samshodhita Harivamsa Anusara.
- Verses lines 100-180: Errana's Harivamsa kanda padyams: `బలియం ఉయ్యవదువు తమకం గలిమిం...` – OCR drops vattu, `గయ్యాము` etc unreadable.
- Sloka blocks lines 280-320, 400-520: Sanskrit adhika patas: `తేన కక నవాన్త్వా...` – nearly unreadable due to Telugu OCR of Sanskrit devanagari.
- End tail 3600-4022: Prabandha Ratnavali verses inserted as corroboration: `తరుణుల పవ్వీగు జన్నుగవ...` etc – appears out of main Harivamsa discussion but author uses to show Vasantadi varnana; OCR relatively clean here.

**Sample opening (exact lines 5-30):**
```text
“అదివిని రోషకషాయితాక్షుడై నరకుడు దానవులతో నిట్లనెను. 'బుషులను చంప్పుడు.
యజ్ఞభూములు ఛిన్నాభిన్నము చేయుడు. వారిని భక్షింపుడు'. అదివిని దానవు లక్స్తే చేసిరి,
అగ్నిని కలచిరి. దర్భలు కాల్చిరి, కమండలములు భగ్నము చేసిరి. హవిస్సులను భక్షించిరి.
పశువులను దహించిరి. మునులు దశదిశల పలాయనము కాగా ముని కన్యలను హరించుకొని
పోయి, ప్రాగ్జోతిషమునకేగి వారితో సంతసించెను” అని భావము. ఇది యంతయు
ననువాదమున ఏబది ఆరు, ఏబది ఏడు పద్యములలో యథామూలముగ నున్నది.
ఇట్లు బ్రాహ్మణులపై, బుషులప్పై, స్త్రీలపై ప్రదర్శితమైన యీ రౌద్ర మనౌచిత్యమున
నాభాసమై మూలమున సంతతము గలదని భావింపవచ్చును.
```

Full raw text preserved in original md.

---

## 2. OCR Normalization Notes

### A. Recurring Error Patterns (real examples from THIS file)

| Pattern | Description | OCR Example in file | Corrected |
|---|---|---|---|
| వ/బ/మ confusion & vattu loss | Labial conjunct misread | బుషులను చంప్పుడు, ప్రాగ్తోతిషమునకేగి | ఋషులను చంపుడు / ప్రాగ్జ్యోతిషమునకేగి |
| య/వ, ర/ఱ, ళ/ల | Liquid confusion | దానవు లక్స్తే చేసిరి, కాల్చిరి | దానవులట్లే చేసిరి |
| Anusvara doubling | Double ma | ఆభాసమైై, సహతము | ఆభాసమై, సహితము / సంతతము |
| Sanskrit footnote garble | Adhika patham reference | హరి॥-(సం) 11- విష్ణుపర్వ ॥- 61 అధ్య్యా!!- 14 నుండి 1/ పంక్తులు -అధిక పారము 26- భం! సం॥ హరి॥అను!! | హరి॥(సం) II - విష్ణుపర్వ - 61 అధ్యా - 14 నుండి ... - అధిక పాఠము 26 - భం॥ సం॥ హరి॥ అను॥ (Bhandarkar Samshodhita Harivamsa) |
| Rasagangadhara sloka mis-copied | Quote of Lakshana | కదరా కాతరాదగతత్వేన వీతాద్యాలంబనత్తేన వా ఠోధోత్సావో | కాతరాలంబనత్వేన నీచాలంబనత్వేన వా యో ఉత్సాహః ... స వీరాభాసః (Rasagangadhara) |
| Sahitya Darpana garble | Second lakshana | బవ్యొావదాద్యూత్సా పా£. దధమప్యాతగతో తథా వీడ | బ్రహ్మవధాద్యుత్సాహః అధమపాత్రగతో తథా వీరాభాసః |
| Telugu padyam vattu loss | Errana verses | బలియం ఉయ్యవదువు తమకం గలిమిం దనకెదంరివులం గన్హుంతన దౌ యలము్యవవారణమవోగ్గులె... | బలియుడగువాడు దొరకుటచే రాక్షసులు దేవతలను లెక్కింపక ... |
| Sanskrit verses in Telugu script | Halant misread | నాంలప్లా కాష్టవావాద్రైో. కాతయామానతుః వల్‌ \| తేల6 | నానాప్రకారైః కాష్ఠవాద్యైః పాతయామాసతుర్బలం etc. (approx) |
| Page numbers in text | | 316, 317, 325, 385, 386 | [Page nos.] |
| ( for గ/అ | Bracket for Ga | (శ్రీకృష్ణుడు, (తోకలు, (దెంచి | శ్రీకృష్ణుడు, తోకలు, ద్రెంచి |
| Danda / Avagraha loss | Halant | వ్లూ/భా/ etc | పూ॥భా॥ (పూర్వభాగము) |

### B. Proper Noun / Key Term Normalization for Part 5

| OCR form | Normalized | Context |
|---|---|---|
| నరకుడు | నరకుఁడు / నరకాసురుఁడు | Son of Bhumi, enemy in Harivamsa |
| కాలనేమి / కాలకలి | కాలనేమి / కాలకలి | Rakshasa, father of cattle/bull demons |
| కాలనేమి ప్పుతులగు వృషభంబులు | కాలనేమి పుత్రులగు వృషభంబులు | Seven bulls, Kumbha's herd in Videha |
| కపిత వృక్షము / కపిత్థ | కపిత్థ వృక్షము | Rakshasa as tree, with govalu as wives/sons |
| గోరూప్పులు / గోవులు | గోరూపులు | Cow-formed rakshasas |
| కాలియుడు / కాళియుడు | కాళియుఁడు | Snake in Yamuna |
| దేనుక / ధేనుక / గర్ధభ వేషధారి | ధేనుకాసురుఁడు | Donkey demon killed by Balarama |
| కేశి / అశ్వరూపధరుండగు కేశి | కేశి | Horse demon |
| ఘోషవంతుడు / ఘోషవంతుండు | ఘోషవంతుఁడు | Cowherd fighter, Nanda's jnati |
| గరుడుఁడు / గరుత్మంతుడు, మయూరుడు | గరుడుఁడు, మయూరము | Garuda vs peacock (Kaalanemi's sons?) actually Kumbha? |
| శిశుపాలుడు, రుక్మి, రుక్మిణి | శిశుపాలుఁడు, రుక్మి | Rukmini kalyanam – veerabhasa |
| పౌండ్రక వానుదేవుఁడు | పౌండ్రక వాసుదేవుఁడు | Imitates Krishna, veerabhasa locus |
| కంసుడు | కంసుఁడు | Bhayanakabhasa analyzed |
| రస॥గం॥, సాహి। దర్ప॥ | రసగంగాధరము, సాహిత్యదర్పణము | Alankara texts |
| భం॥సం॥ హరి॥ | భండార్కర్ సంశోధిత హరివంశము | Critical edition |

---

## 3. Detailed English Explanation

**Transparency:** Verified by close reading lines 1-800 (Naraka, Kalanemi definitions), 800-1300 (cow/bull episodes, Ghoshavanta), 1200-1700 (Kaliya, Dhenuka, Kesi), 2000-2500 (Garuda-Mayura, Rukmini, Shishupala), 2400-3300 (Paundraka, Kamsa). Sanskrit adhika patha slokas are garbled but gist verified via Telugu translation that follows each. End tail 3600+ Prabandha Ratnavali insertion inferred as comparative material.

**Academic framing:** This Part 5 is almost entirely Harivamsam → Veerabhasa section. Thesis argues Errana's Harivamsa retains 25+ veerabhasa instances, mostly tiryag-gata (animal) and adhama-patra-gata (rakshasa). Author uses twin definitions:

- Rasagangadhara: utsaha (enthusiasm) located in kata ra / katara (coward/base) or with pitraadi (father etc.) as alambana is veerabhasa.
- Sahitya Darpana: brahma-hatyaadi mahapataka utsaha and adhama-patra veera = veerabhasa.

### Scene-by-scene:

**3.1 Naraka's Raudra on Rishis (Stri? actually Harivamsa Vishnu Parva ch.11-91)**
- Naraka, rosha-kashayitaksha, orders danavas: kill rishis, destroy yajna-bhumi, eat havis, burn darbha, break kamandalus, burn cattle, abduct muni-kanyas to Pragjyotisha.
- Telugu verses 56-57 describe yam. Raudra directed at brahmins, rishis, women = anuchita (improper target) → Raudrabhasa. Author notes source and translation match.

**3.2 Definition block (pp 316-317)**
- Author cites both lakshanas before analyzing cases. Establishes methodological ground.

**3.3 Kalanemi vs Devas (Case 1)**
*Ch. Harivamsa Purva Bhaga-4th Ashvasa p.??*
- Kalanemi strong boon holder, challenges devas. Both armies display parakrama = veera utkarsha.
- Then specific defeats:
  - Indra with Airavata attacked with gada, falls; elephant flees. Indra's veera bhanga = veerabhasa because based on devatas as alambana? Actually author says both: Kalanemi's veera on devatas is improper (adhama? deva as target?), and Indra's defeat is bhanga leading to abhasa.
  - Varuna: Kalanemi breaks Varuna-pasha with arrows, wounds body, makes him vimukha (retreat). Varuna is dikpala, respectable → Kalanemi's veera = anuchita veeram = abhasa.
  - Mrityu, Kinnaras, Yama: tramples Mrityu, frightens Kinnaras, makes Yama's bull's horns broken, kaladanda bent. Again devata-tiraskara = abhasa.
  - Surya, Chandra, Agni: displaces Surya from svar-nav doorway, pushes Chandra among stars, makes Agni durhathi? Takes their sthanas, brings bhutadhatri and bhuvanas under his shasana. Gandharvas serve him, devatas scattered.
- Kalanemi then praises Vishnu (even while opposing) – not stutotkarsha but Vishnu mahatmya: Madhu-Kaitabha vadha in Ekarnava, Hiranyakasipu chest ripped by nakhagra, Trivikrama avatara in Aditi garbha, chakra destroying rakshasas, being Aurvagni to daitya. He uses names Vaikuntha, Ananta, Vishnu – acknowledges paramya. This is shatru-parakramangikara – acceptance of enemy's might, still abhasa.
- Concludes with Kalanemi vadha by Vishnu. Moola (Sanskrit) in ch 47-48, verses 15-31 describe devasura yuddha.

**3.4 Kapitta Vriksha – Cow battle (Cases 2-4)**
*Purva Bhaga 6th Ashvasa – around padyams 60-90, adhika patha 11, ch 53*
- Story: Virochana's son Bali? Actually demon named Kalanemi's associate? Here called Kalakali (?) becomes Kapittha tree near Yamuna. His 7 wives become 7 cows (governed?), thousand calves? 
- Krishna-Balarama uproot tree: varnana – fruits, branches, roots cutting like body parts of rakshasa. Text: `రూపుమాపె తరురూప ధీర దైత్యాధమున్` – so tree is rakshasa, so heroic act but laukika drishti it's a tree → no paraspara jighamsa, no vibhava-anubhava samriddhi → Veerabhasa tiryag/vriksha-gata.
- Then cows (Kalakali's sons' mothers?) attack:
  - Gopas flee, Krishna laughs, catches each cow by hind legs, smashes, uses as weapons, kills. Some die as cows, some as rakshasas – shava-sankula, rudhira-purna. 
  - Rasa analysis: Khura, shringa, vala, danta as weapons only; no proper verbal challenge/gaatr aarambha. Goru pala rakshasas showing veeram is tiryag-gata → abhasa. Krishna's veera on tiryak = also abhasa but justified? Author notes auchitya added because they revealed as rakshasas.
- Kalakali's wives (cow-formed): Krishna does NOT show vadha-utsaha, only drives them away: tail-catching, horn-breaking, hand-beating, but not killing because gho-sw arupa. Their humkara is tiryag-gata abhasa; Krishna's non-killing is NOT abhasa (proper). Author cites Dr Peri Suryanarayana's research noting this as feature of Krishna charitra.
- Adhika Patha evidence: Bhandarkar 53rd adhyaya lines 215-278 describe same – trees felled, gopas, Kalakali etc. Anuvada = yathamulam.

**3.5 Vrishabhas of Kumbha – Nila Parinayam (Case 5)**
*Purva Bhaga 6th Ashvasa 122-160*
- Background: Kalanemi's 7 sons born as bulls in Kumbha's (gardabha? Kumbha's) herd in Videha kingdom, after death fighting Tarakasura.
- They plan: Krishna will come to Kumbha (as bandhu) to ask for Nila? Actually Nila? Wait: in Errana, Nagnajiti/Nila? Here text says Nila parinayam ghattam. Kumbha's daughter Nila. So bulls create havoc to lure Krishna.
- Their vijrimbhana:
  - Eduring those who oppose (odesi), kill cows/calves in herds, disrespect balavants, destroy fields (sasyam) – krishivalas complaint to king: `యముడైనను వచ్చి వానిని అదిగమించలేడు`. 
  - Balavants tried nets, traps (valalu, urulu) but defeated, `bo tu vadi, tokkuvadi, chikkuvadi` – etc.
- Ghoshavanta fight (sub-case 5a): Nanda's jnati Ghoshavanta boastful: `నా పరాక్రమము, వ్యాయామము ఈ వృషభముల గెలువజాలనిచో నింకేల? వేయిమాటలేల? నా భుజవజ్రాయుధమున...'`. Gatra-ambha: bhuja-sphota, simha-garjana – but target is bulls → anuchita – veerabhasa. Bulls gore him with long horns, trample, throw far – his dorvikrama adhah-krita → his veeram abhasa.
- Krishna's chinta: `ఈ దుష్టపు టాబోతులతో నితడేల తలపడెను?` – indicates Krishna sees anauchitya.
- Krishna vs Bulls (5b): Krishna announces: `బాగలంచితిరి... మాకు బందుల...` – challenges. Bala tries to stop? Balarama says? Actually Balarama tries to stop? Text: Balarama says `వద్దని వారింపగా` but Krishna insists. Nanda, Yashoda etc kshobha, Kumbha happy? etc. Krishna fights bulls with bare hands? Described similar to cows – catching horns, etc. Since rakshasa-amsa known, Krishna's action is uchita, but still tiryag-gata form gives abhasa tint; yet author seems to treat bulls' veera as abhasa, Krishna's as sva? Need careful: Author says bulls' rakshasa-amsa makes their parakrama veera but tiryag-gata → abhasa. Krishna's is ripuvadha, bandhu-rakshana, kanya-labha (Nila) → dharmya, not abhasa? Actually he lists as satkirti, ripuvadha, bandhu-rakshana, kanyalabha → justified.

**3.6 Kaliya (Case 6)**
*Ashva 6, around padyam 150?*
- Krishna falls into Yamuna hrada, Kaliya appears with raktaksha, jvala-like tongue, panchashira. His family (dara-putra-bhritya) joins. Battle with phana etc.
- Anubhavas: phana beating, kora? But tiryag (snake). Kaliya's fear later and sharanagati: blood in mouth, says `అజ్ఞానమున రోషము చూపితిని, విషములేక నీ వశమైతి` – displays bhaya. Mulavadi similar. So both veera and bhayanaka tiryag-gata → abhasa.

**3.7 Dhenuka – Donkey demon (Case 7)**
*Vishnu Parva ?*
- Dhenuka and followers take gardabha rupa, challenge Balarama. Khura-tadana dust swallows sky, andha-tamas, killing etc. Their veera described in 1-2 padyas. Since tiryak donkey = abhasa.

**3.8 Kesi – Horse demon (Case 8)**
*Vishnu Parva 22 adhyaya*
- Kesi as asva, described: rear legs kick, biting, trampling, eating human flesh, blood drinking. About 12 padyas. Behavior same as Dhenuka. Tiryag-gata veera = abhasa.

**3.9 Shakata-asura? Actually Shakatabhanga mentioned briefly line ~300-330, but mainly Kapitta?**
- Short note: infant Krishna crying sweetly, breaks cart with foot – Shakatasura in aprani-rupa (inanimate). Again adhama?

**3.10 Garuda – Mayura fight (Case 9)**
*6th ashvasa ~96-98*
- Garuda vs Mayura (peacock). Garuda angry, Mayura? Both birds. Anubhavas: nakha-darana, mukha-chilchuta, paksha-tadana. Then Garuda pins Mayura with pada, crushes, throws from sky like surya-bimba falling. Pakshi-sahaja actions – no human parakrama → Veerabhasa. But author notes if Garuda-Mayura considered devata-murti (lokottara), then not tiryak? Debate.

**3.11 Rukmini Swayamvara – Shishupala & Rukmi (Cases 10-11)**
- Shishupala in varavesha, angry at Krishna: `నేనే బలవంతులగు యాదవులను...`, `క్షత్రియుడు కాడు, యాదవుడు, గోపాలురచే పెంపబడి, పశుప్రవృత్తి... నదా పరభార్యగమన` etc – accuses Krishna of strip? Claims will kill Krishna and bring Rukmini. Anuvada 99-104 yathamulam (adhi 11-8 - 37-56). His pragalbha (boasting) in presence of rajas = veerabhasa? Because his parakrama is against Krishna (who is superior) and his motive is para-bharya, so adhama.
- Rukmi: his words not in mula but his defeat is similar mula-anuvada same; no avajna-vakya, so no veerabhasa there?

**3.12 Paundraka Vasudeva (Case 12) – Major (40 padyas)**
*Uttara Bhaga 6th ashvasa*
- Paundraka, king of Karusha, imitator, gathers svapaksha rajas, boasts in sabha: has spies info about Krishna's Kailasa yatra? Actually Krishna went to Kailasa? He says will defeat Krishna.
- More pragalbha when confronts Krishna's army? Actually confronts Balarama? Text: `పౌండ్రుడు స్వపక్ష రాజుల ముందు స్వపరాక్రమమును గూర్చి ప్రగల్భములు...` etc.
- Duta episode: When Krishna returns, Paundraka sends duta saying: `కృష్ణుడెక్కడ? పసులకాపరి యోధుడగునా? గోహత్య, స్త్రీహత్య చేయువాడు...`, `నా బాలికి? నా పేరు చిహ్నములు విడువు... కారణజన్ముడను...` – classic megalomaniac imitation, his chakram etc false. This duta's avajna and pragalbha = veerabhasa.
- Direct combat with Krishna: again boasts `అవననాదుల...` etc – all pragalbha.

**3.13 Kamsa – Bhayanakabhasa (Case 13) mixed with Veera**
*Around asvasa 7?*
- Kamsa fears Krishna: sees bhayankara rupa of Krishna with knitted brows, tight fist, biting lower lip – chittam. He confesses fear, yet simultaneously shows veera-raudra: `నాకేవండయినన్ పినాకధరుండయినన్... ఇంద్రుడైనను శివుడైనను...` – says even Indra/Shiva cannot oppose him. Also curses Vasudeva for trying to install Krishna as Mathura king, calls him kritaghna, nishthura.
- Analysis: Fear is genuine (satya) but because Kalanemi avatara (purva-durvasana), his fear in mahashura like Kamsa becomes bhayanakabhasa? Also his veeralapas when combined with bhaya = veerabhasa + bhayanakabhasa. Narada revealing Kalanemi avatara explains his durvasana.

**3.14 Tail Prabandha Ratnavali insertion (pp 385-386)**
- Suddenly 10-15 padyas from Prabandha Ratnavali quoted: Nagara-varnana, samudra, bazaar (komatulu) – `అమ్మెదననిన పద్మాక్షు కౌస్తుభమైన వెరవక కొనియెడు...`, Malayamaruta varnana `ఘన సార కస్తూరికా...`, Vasantha varnana `పల్లవ పుష్ప సంపదల బంచి వసంతుడు...`, Sringara heroine varnana `మదన విలేకార మంత్ర...`. Purpose unclear in this part, but seems author is quoting comparative puranic varnanas or noting that such varnanas do NOT contain abhasa – they are uddipanas? Or maybe scanning artifact – these padyas belong to Errana/Harivamsa? Actually Prabandha Ratnavali is collection; author uses them to show typical varnana methods. Marks end of Veera chapter.

**Narrative vs Academic order:**
- Thesis order: Veerabhasa definition → 13+ cases chronologically as per Harivamsa storyline (Kalanemi early, then Krishna baala-leela demons in Vrindavan (Kapitta, Dhenuka, Kesi, Kaliya), then teenage/young adult – Garuda-Mayura (related to Nila?), Rukmini, Paundraka, Kamsa). So follows Krishna biography.
- This part ends just before transition to next rasa (likely Karuna, Shanta in Stri Parva etc? But this part still Harivamsa).

---

## 4. Literary Commentary

**Genre of source:** Harivamsa is khila (appendix) to Mahabharata; Errana's Telugu Harivamsa (14th c.) is prabandha with kavya features. Thesis is vimarsha-grantha (literary criticism) applying Sanskrit alankara to Telugu.

**Genre of this Part:** Systematic case-study section: “Harivamsa-gata Veerarasabhasa sandarbhamulu”. Style: For each incident – (a) katha summary in author's words, (b) direct Telugu padyam quote (often with OCR errors), (c) bhava paraphrase, (d) Sanskrit mula comparison (Bhandarkar adhika patha slokas, often quoted then Telugu bhavamu), (e) rasa analysis – why anuchita, why abhasa, whose abhasa.

**Structure devices in thesis:**
- Double citation: Telugu verse + Sanskrit sloka + footnote citing `హరి॥-(సం) ... అధిక పాఠము ... భం॥సం॥` – shows source-critical awareness.
- Use of tiryag-gata as automatic abhasa trigger (animals, trees). Yet author nuances: when animal is actually rakshasa, auchitya added, but still abhasa due to laukika rupa.
- Upameya pattern: Krishna's actions against tiryak are excused if vadha-utsaha is ripu-vadha, go-paripalana, etc.; animals' actions remain abhasa.

**Alankara theories invoked:**
- Mammata, Jagannatha definitions of veerabhasa quoted at start.
- Auchitya (propriety) as core metric.
- Vibhava-anubhava-sanchari: Author notes where anubhavas missing due to tiryak nature, e.g., Kapitta tree fight has no paraspara vaagroopa anubhavas or gatrambha anubhavas, thus fails to nourish rasa → abhasa.
- Tiryak exception debate for Garuda: some say Lokottara devata, not tiryak, so not abhasa.

**Poetic devices in Errana (as highlighted):**
- Utpreksha in Garuda-Mayura fight: `ఆకాశమునుండి సూర్యబింబమువలె కాంతినశించి...` for falling peacock.
- Rupaka: `రూపుమాపె తరురూపధీర దైత్యాధమున్` (tree as rakshasa).
- Vyajastuti? Kalanemi praising Vishnu while enemy – satru-parakrama-angikara.
- Virodha-abhasa in Kamsa fearing yet boasting.

---

## 5. Vocabulary — Thematic Glossary (Specific to Part 5)

**Royalty / Court / Politics:**
- ప్రాగ్జ్యోతిషము - praagjyotishamu - Pragjyotisha kingdom of Naraka
- దిక్పాలకుడు - dikpaalakuDu - guardian of direction (Varuna)
- చతురంగబలము - chaturanga-balamu - fourfold army
- సభలో ప్రగల్భములు - sabhalo pragalbhambulu - boasts in assembly (Paundraka)
- దూత - duuta - messenger (Paundraka's messenger to Krishna)

**Battle / Weapons / Violence:**
- వధోత్సాహము - vadha-utsaahamu - enthusiasm for killing (core for veera)
- గద - gada - mace (Kalanemi vs Indra)
- వరుణపాశము - Varuna-paashamu - noose of Varuna
- ఖుర, శృంగ, వాల, దంత - khura, shringa, vaala, danta - hoof, horn, tail, tooth as weapons of cows/bulls
- పిడికిట పొడుచు - pidikiTa poDucu - punch/pierce with fist
- శకటము - shakatamu - cart (Shakata-asura)
- కపిత्थ వృక్షోన్మూలనము - kapittha-vrikshonmuulanamu - uprooting Kapittha tree

**Law / Dharma / Ethics (Auchitya):**
- అనుచిత వీరము - anuchita veeramu - improper heroism
- అధమపాత్రగతము - adhama-paatra-gatamu - located in base character
- తిర్యగ్గతము - tiryag-gatamu - located in animal/unmoving
- అప్రాణిరూపము - apraani-ruupamu - inanimate form (cart demon)
- బ్రహ్మహత్యాది మహాపాతకము - brahma-hatyaadi mahaapaatakamu - great sins including brahminicide
- ఆభాస ప్రయోజకము - aabhaasa prayojakamu - causing semblance

**Family / Relationships:**
- కాలనేమి పుత్రులు - Kaala-nemi putrulu - sons of Kalanemi (7 bulls)
- కాలకలి భార్యలు - Kaalakali bhaaryalu - wives of Kalakali as cows
- తారకామయ సంగ్రామము - Taarakaamaya sangraamamu - war with Tarakasura where Kalanemi's sons died, reborn as bulls
- పిత్రాద్యాలంబనత్వము - pitraadi-aalambanatvamu - father etc. as alambana (support) – leads to abhasa per definition
- జ్ఞాతి - jnaati - kinsman (Ghoshavanta is Nanda's jnati)

**Religion / Myth / Cosmology:**
- ఏకార్ణవము - ekaarnavamu - single ocean at dissolution (Madhu-Kaitabha vadha)
- వైకుంఠ, అనంత, విష్ణు - Vaikuntha, Ananta, Vishnu – names used by Kalanemi acknowledging Vishnu's paramyam
- యముని మహిషము / ఎనుబోతు - Yamuni mahishamu / enubotu - buffalo of Yama, whose horns broken
- కాలదండము - kaala-dandamu - Yama's staff
- గోరూప రాక్షసులు - go-ruupa raakshasulu - cow-formed demons

**Verbs / Academic Analysis:**
- పరిశీలింపవలసియున్నది - parisilimpavalasiyunnadi - needs to be examined
- యథామూలముగ నున్నది - yatha-mulamuga nunnadi - is as per original (translation faithful)
- విజృంభించె / విజృంభణము - vijrimbhince / vijrimbhanamu - to flourish, display vigor
- నిర్వహణమున - nirvahanamuna - in execution/narrative management
- పోషణము - poshanamu - nourishment (of rasa)
- ద్యోతక మొనర్చు - dyotaka monarcu - to indicate, suggest
- స్పురణము - sphuranamu - manifestation

**Honorifics / Textual citations:**
- పూ॥భా॥ - Poo. Bhaa. = Purva Bhagamu (first part of Harivamsa)
- ఉ॥భా॥ - U. Bhaa. = Uttara Bhagamu
- ఆశ్వా॥ - Aasvaa. = Ashvasamu (canto)
- హరి॥-పూ॥భా॥-6 ఆశ్వా॥ - Hari – Purva Bhaga – 6 Ashvasa
- భం॥ సం॥ హరి॥అను॥ - Bhandarkar Samshodhita Harivamsa Anusaara
- అధిక పాఠము - adhika paathamu - additional passage in critical edition
- శ్లో॥ - sloka number

**Rasa Theory Specific:**
- వీరరసాభాసము - veera-rasa-abhasamu - semblance of heroic rasa
- వీరాభాస ప్రతిపాదకము - veeraabhaasa pratipaadakamu - establishing veerabhasa
- ఉత్సాహము - utsaahamu - sthayi bhava of veera
- భయానకాభాసము - bhayaanaka-aabhaasamu - semblance of fearful rasa (Kamsa, Kaliya)
- రౌద్రాభాసము - raudra-abhaasamu - semblance of furious rasa (Naraka on rishis)
- పరాక్రమ ప్రకటనము - paraakrama prakatanamu - display of valor (anubhava of veera)
- గాత్రారంభానుభావములు - gatraarambha-anubhavamulu - bodily beginning gestures (arm twirling etc.)
- వాగ్రూపానుభావములు - vaagroopa-anubhavamulu - verbal gestures (boasts, challenges)

---

## 6. Character and Timeline Updates

### Character List (appearing in THIS Part only)

| Name | Role | Relationships | Arc / Contribution in Part 5 |
|---|---|---|---|
| **నరకుడు (Naraka)** | Rakshasa, son of Bhumi | Ruler of Pragjyotisha, enemy of devas/rishis | Orders destruction of yajna-bhumi, rishi-kanyas abduction → his raudra = raudrabhasa |
| **కాలనేమి (Kalanemi)** | Rakshasa, boon-holder | Father of 7 bulls? Actually father of cows? Enemy of devas, avatara to Kamsa later | Defeats Indra, Varuna, Yama, Surya etc – his veera anuchita; praises Vishnu acknowledging paramya; finally killed by Vishnu |
| **ఇంద్రుడు, వరుణుడు, యముడు, సూర్యుడు, చంద్రుడు** | Devas / Dikpalas | Victims of Kalanemi | Their defeat shows veerabhasa because respectable, but also their parakrama samsara? |
| **విష్ణువు / శ్రీకృష్ణుడు** | Avatar, protagonist | Son of Vasudeva, adopted by Nanda | Appears as child/adult defeating demons; his veera against tiryak justified by rakshasa revelation; spares cow-wives; kills bulls, Kaliya, Dhenuka? Actually Balarama kills Dhenuka, Krishna kills Kesi etc. |
| **కపిత్థ వృక్ష దైత్యుడు (Kalakali? Kalakali?)** | Rakshasa as tree | Husband of cow-demons, father of calf-demons | In Kapittha form; uprooted by Krishna + gopas – tiryak/vriksha veerabhasa |
| **గోరూప రాక్షసులు (cows & calves)** | Rakshasas in cow form | Wives/sons of Kapittha demon, also Kalakali putras | Fight with horns/hoofs, die as cows or rakshasas; their vadha-utsaha = tiryag veerabhasa |
| **వృషభములు – Kumbha's bulls (7)** | Kalanemi's sons reborn as bulls | Brothers, sons of Kalanemi, in Kumbha's herd in Videha | Destroy crops, cannot be controlled; defeat strong men; finally Krishna defeats them to win Nila |
| **ఘోషవంతుడు** | Gopa yoda, Nanda's jnati | Cowherd fighter | Boasts veera, fights bulls, defeated – his veera = veerabhasa due to improper target & failure |
| **కుంభకుడు (?) Kumbha** | Gopa owner of herd | Father of Nila (in Nila-Parinayam) | Cannot control bulls, calls Krishna |
| **కాళియుడు** | Naga, serpent | Resident of Yamuna hrada, with family | Shows veera (phana) then bhaya, sharanagati – tiryag abhasa |
| **ధేనుకాసురుడు** | Donkey demon | Asura disguised as gardabha in tala forest | Attacks with khura, dust – tiryag veerabhasa, killed by Balarama (mentioned) |
| **కేశి** | Horse demon | Asura as asva | Similar to Dhenuka, attacks gopas, man-hamsa eating – tiryag veerabhasa |
| **శకటాసురుడు** | Cart demon | Asura in aprani rupa | Tries to kill infant Krishna, broken by foot – inanimate abhasa? |
| **గరుత్మంతుడు / గరుడుడు & మయూరుడు** | Pakshis, but lokottara? | Garuda is Vishnu vahana, Mayura maybe demon? | Fight with claws/beaks – pakshigata veeram = veerabhasa; debate whether devata => not tiryak |
| **శిశుపాలుడు** | King of Chedi | Enemy of Krishna, suitor for Rukmini | In Rukmini swayamvara, abuses Krishna as gopala, pasuvritti, para-bharya-gamana, boasts will kill Yadavas – his veera = veerabhasa (adhama + pragalbha) |
| **రుక్మి** | Brother of Rukmini, king of Vidarbha | Brother of Rukmini | Fights Krishna for Rukmini, defeated – not much pragalbha, so less abhasa per author |
| **పౌండ్రక వాసుదేవుడు** | King of Karusha / Pundra | Imitates Krishna's titles, chakra etc. | Major abhasa locus: 40 padyas of pragalbha, sends duta abusing Krishna, claims karanajanma – veerabhasa par excellence |
| **కంసుడు** | King of Mathura, maternal uncle of Krishna | Son of Ugrasena, avatar of Kalanemi per Narada | Fears Krishna (bhayanakabhasa), yet boasts that Indra/Shiva cannot face him (veerabhasa), accuses Vasudeva of kritaghnata – complex mix; Narada reveals purva-durvasana explains fear |
| **వసుదేవుడు, నందుడు, యశోద, బలరాముడు** | Krishna's family | | Chinta, varana attempts – show auchitya perspective; Balarama warns against bull fight |

### Chronological Timeline (Harivamsa story order vs Thesis discussion order)

1. **Kalanemi yuga (before Krishna):** Kalanemi obtains boons, conquers devas – early Harivamsa Purva. (Timeline earliest)
2. **Tarakamaya sangrama:** Kalanemi's 7 sons die fighting Tarakasura, reborn as bulls in Kumbha's herd (future Nila ghatta) – explains bull origin.
3. **Naraka episode (Harivamsa Vishnu Parva ch.59-91):** Naraka persecutes rishis, steals muni-kanyas → raudrabhasa.
4. **Krishna Vrindavana Balya (age ~5-10):**
   - Kapittha tree uprooting + cow/calf demons (adhika patha 11)
   - Dhenuka vadha (donkey) by Balarama
   - Shakatasura bhanga (infant)
   - Kesi (horse) vadha
   - Kaliya damana (Yamuna)
5. **Nila / Vrishabha Parinayam (age ~12-15):** Kumbha cannot control bulls → Ghoshavanta fails → Krishna defeats 7 bulls → wins Nila.
6. **Garuda-Mayura fight (interlude, before Dwarka?):** Occurs in course of Nila story.
7. **Mathura – Kamsa fear (before Krishna's birth to Krishna age ~15):** Kamsa's bhaya even before Krishna slays him; Narada tells Kalanemi avatara.
8. **Rukmini Swayamvara (Dwarka phase):** Shishupala, Rukmi challenge Krishna – veerabhasa.
9. **Paundraka Vasudeva (later Krishna leela, after Rukmini):** Paundraka's imitation and challenge – culmination of veerabhasa (40 verses) – Uttara Bhaga 6th Ashvasa.
10. **Thesis discussion (2005 text):** Author groups these 25 cases under Veera, notes source comparison – anuvada often yathamulam, sometimes expanded.

---

## 7. Short Telugu Excerpts (Evidence tied to claims)

1. **Raudrabhasa of Naraka – supports definition of anuchita target (brahmins, women):**
> “అదివిని రోషకషాయితాక్షుడై నరకుడు దానవులతో నిట్లనెను. 'బుషులను చంపుడు. యజ్ఞభూములు ఛిన్నాభిన్నము చేయుడు... ముని కన్యలను హరించుకొని పోయి, ప్రాగ్తోతిషమునకేగి వారితో సంతసించెను' ... ఇట్లు బ్రాహ్మణులపై, బుషులపై, స్త్రీలపై ప్రదర్శితమైన యీ రౌద్ర మనౌచిత్యమున నాభాసమై”

2. **Veerabhasa lakshana from Rasagangadhara – supports literary commentary:**
> “కదరా కాతరాదగతత్వేన వీరాలంబనత్వేన వా యోధోత్సాహో ... రసాభాసః” – 'హీనులు, పిరికి వారును నగు వారి యందు గలదియు, పిత్రాదు లాలంబనముగా గలదియు నగు నుత్సాహము వీరరసాభాస మగును' 

3. **Kalanemi's victory over Indra – supports veerabhasa case:**
> “కాలనేమి గదతో నైరావతమును మోది, ఇంద్రుని వక్షమును నొప్పించుటతో ఏనుగుతోసహ అతడు క్రిందబడెను. ఏనుగు పారిపోయెను. ఇచట నిందుడు కాలనేమిచే పరాజితుడగుట వర్ణితము.”

4. **Cow-demon battle – supports tiryag-gata veerabhasa analysis:**
> “అయ్యా పూర్వనినదంబునకుం గనలి యయ్యసురకొడుకులు గోరూపులగు తల్లులకడనున్న పొగరుకోడెలు వేలసంఖ్యలు చెలంగి ... ఖురశృంగ వాలదంత ప్రహరణంబులై పొదివినం ... శ్రీకృష్ణుడు నగుచు వాని నొండొండ యొడిసి కడకాళ్లు వట్టి విసిరియు”

5. **Ghoshavanta's improper boast – supports anachita alambana:**
> “ఈ యాటోతుల నిట్లు బట్టుకొన నింకేలా నా పరాక్రమ వ్యాయామమునకు? చూడుడిదే కన్నారంగ నన్నొక్కనిన్ వేయి మాటలేల? ... భుజవజ్రాయుధమున వీనిని పర్వతములవలె కూల్చెదనని ఘోషవంతుడు పలికెను. ఈ మాటలు వృషభములు నుద్దేశించి పలుకదగినవి కావు. ఒక వీరునుద్దేశింపదగినవి. అందుచే ననౌచిత్యమున వీరాభాస ప్రయోజకములగు ననుభావములు”

6. **Kamsa's mixed bhaya-veera – supports bhayanakabhasa claim:**
> “ఈ దుష్టపుటాబోతులతో నితడేల తలపడెను? ... నాకేవండయినను బినాకధరుండయినను సాటి రాడు రణమున ... ఇంద్రుడైనను శివుడైనను నాతో నెదిరించి పోరాడజాలరని ... కంసుని వీరాలాపములు ... భయము వ్యక్తమైనచో నది భయానకాభాసమని ఎరుంగనగును.”

---

## 8. Scope & Next Steps

- **This part covers ONLY:** Harivamsa (mostly Purva Bhaga 4th & 6th Ashvasas, Vishnu Parva 22nd-24th & adhika pathas) – Veerabhasa (~25 instances), some Raudrabhasa (Naraka) and Bhayanakabhasa (Kamsa, Kaliya sharanagati). No Stri Parva / Shanti Parva yet – that may be in Part 6 hint says, but this file ends with Prabandha Ratnavali verses possibly bridging to next chapter on Sringara/varnana.
- **Comparison with earlier parts:** Part 3-4 were Adi-Virata-Udyoga-Drona; Part 5 continues Harivamsa which Part 4 started? Actually Part 4 likely had Hiranyakasipu etc. Part 5 completes Harivamsa Krishna leela demons (Kapittha, Dhenuka, Kesi, Kaliya, Vrishabhas, Paundraka) – matches thesis TOC expected Harivamsa chapter.
- **Confidence:** High for Telugu summaries (author paraphrases clearly), Medium for Sanskrit sloka exact text due to heavy OCR garble – used Telugu bhavamu after each sloka as proxy.
- **Next steps:** 
  - Part 6 should contain Harivamsa Uttara, Narasimha Purana, final Upasamharam, bibliography – needs analysis.
  - Build consolidated index of all 25+ veerabhasa cases across thesis for final synopsis.
  - Cross-check Bhandarkar critical edition line numbers cited (e.g., Vishnu Parva 61 Adh. 14..., 53 Adh. 215-278 etc.) against actual edition to clean OCR.
  - Extract garu-da-mayura and Paundraka duta verses which were only partially OCR'd for full transliteration.
  - Suggest to re-OCR Sanskrit footnotes with Sanskrit OCR model.

---

---

[Sundarayya Vignana Kendram: kavaitarayamau-vaaarai-racanalau-rasaaabhaaasa](https://sundarayya.org/kavaitarayamau-vaaarai-racanalau-rasaaabhaaasa-paraisaiilanamau)
