**Name:** Lucía Sandoval  
**Modul:** AIGUW · HSLU · HS26  
**Modell-Typ:** LoRA auf Z-Image Turbo (Tongyi-MAI/Z-Image-Turbo)

![Titelbild: Elena rennt im orangen Pullover durch die Herbststrasse](outputs/titelbild.png)

*Hinweis: Bei diesem Bild war der LoRA-Node im Workflow nicht verbunden – es zeigt also das Basismodell Z-Image Turbo ohne mein LoRA.*

---

## 1. Idee & Kontext

Die Geschichte stammt aus dem Modul **Storytelling**: Sie erzählt von Elena, die sich entscheiden muss, ob sie ihren orangen Lieblingspullover anbehält oder den blauen anzieht, den ihre Mutter möchte. Die Illustrationen zu dieser Geschichte habe ich im **Mentorat** gemacht, in dem ich diese Geschichte erzählen wollte. Mein Ziel in AIGUW war, einen eigenen Stil zu schaffen: meinen Zeichenstil kombiniert mit dem Licht-und-Schatten-Stil von dramatischen Fotos. Damit wollte ich die Szenen meiner Geschichte als filmische Bilder neu interpretieren. Dafür habe ich drei LoRAs trainiert: zuerst «Sombrateatro», dann «Carboncillo» (meine Kohlezeichnungen) und zuletzt «lcnoir», einen dunklen, filmischen Fotolook.

[Für welches Medium / welchen Kontext? z. B. Moodboard, Filmplakat, Storyboard …]

---

## 2. Dataset

| | Training 1: Sombrateatro | Training 2: Carboncillo | Training 3: lcnoir |
|---|---|---|---|
| Name im AI-Toolkit | `lucia_sand` | `lucisa_sand_carboncillo` | `lucia_neuestyle` |
| Anzahl Bilder | 8 | 4 | ca. 10 |
| Inhalt | dunkle, filmische Fotos (Theater, Treppenhaus, Stadt) | eigene Kohleporträts (alter Mann, Sänger, junger Mann mit Brille, Hund) | dunkle, filmische Fotos (Treppenhaus, Frau am Fenster, Stadt, Schatten) |
| Quelle | [ ] | eigene Zeichnungen (Handyfotos) | Pinterest |
| Trigger-Wort | `Sombrateatro` | `Carboncillo` | `lcnoir` |

**Auszug aus dem Dataset (Training 3: lcnoir):**

![Dataset-Auszug lcnoir](dataset/uebersicht.png)

**Training 1 (Sombrateatro):** ![Dataset Sombrateatro](dataset/uebersicht-sombrateatro.png)

**Training 2 (Carboncillo):** ![Dataset Carboncillo](dataset/uebersicht-carboncillo.png)

**Captioning:** Jedes Bild hat eine kurze Beschreibung auf Englisch, mit dem Trigger-Wort am Anfang. Beispiele:

```text
Carboncillo, close-up portrait of an elderly man with deep wrinkles, bushy eyebrows and long hair, looking to the side
lcnoir, top-down view of a spiral staircase, a woman in a red dress lying on the floor at the bottom
```

**Kuratierung:** Für lcnoir habe ich nur Fotos mit derselben Stimmung behalten (dunkel, ein einzelnes warmes Licht, viel Schatten). Aussortiert habe ich meine farbige Illustration (Zeichnung und Foto gemischt verwirrt das Modell) und die Parfum-Schachteln «Opulence» (viel Text und Logos, die das Modell schlecht kopieren würde).

---

## 3. Training

| Parameter | Sombrateatro | Carboncillo | lcnoir |
|---|---|---|---|
| Basismodell | FLUX.1-dev (black-forest-labs) | Z-Image Turbo (w/ Training Adapter) | Z-Image Turbo [prüfen] |
| Tool | Ostris AI-Toolkit | Ostris AI-Toolkit | Ostris AI-Toolkit |
| Steps | 3000 | 1000 | 3000 (Checkpoint alle 250 Steps) |
| Learning Rate | 0.0001 | 0.0001 | [ ] |
| Rank / Alpha | 32 | 16 / 16 | [ ] |
| Trainingsdauer | [ ] | [ ] | ca. 70 Minuten |
| LoRA-Datei | `lucia_flux_teatro_Sombrateatro` [prüfen] | `Luciasand_` | `luciasando_Turbo_lcnoir` |

**Verlauf Training 3 (lcnoir):** Testbilder mit Szenen aus meiner Geschichte, von Step 0 bis 3000. Man sieht, wie die Bilder mit jedem Schritt dunkler, wärmer und filmischer werden.

![Testbilder pro Epoche](training/epochen-vergleich.png)

**Verlauf Training 2 (Carboncillo):**

![Samples Carboncillo](training/samples-carboncillo.png)

---

## 4. Iterationen

### Training 1 – Sombrateatro
- **Setup:** 8 dunkle, filmische Fotos (Theater, Treppenhaus, Stadt), Trigger `Sombrateatro`.
- **Beobachtung:** In diesem ersten Versuch habe ich alles gemischt, was ich ausprobieren wollte. Das Ergebnis war deshalb auch eine grosse Mischung, ohne klaren Stil.
- **Änderung für den nächsten Versuch:** Ich wollte mich auf eine Sache konzentrieren und habe ein LoRA nur mit meinen eigenen Kohlezeichnungen trainiert.

### Training 2 – Carboncillo (Kohlezeichnung)
- **Setup:** 4 Fotos meiner Kohleporträts, Trigger `Carboncillo`, 1000 Steps, Rank 16.
- **Beobachtung:** Weil ich nur wenige eigene Zeichnungen hatte, waren die Ergebnisse schwach. 4 Zeichnungen waren zu wenig. Die Gesichter in den Samples sahen zwar gezeichnet aus, aber eher allgemein und nicht wie mein Strich. Die Katze blieb ein Foto, und das Trigger-Wort allein ergab einen Stein – das Modell verstand «Carboncillo» als «Kohle». Zum Vergleich ein Bild mit «charcoal drawing» ohne LoRA: [`outputs/versuch-ohne-lora-kohle.png`](outputs/versuch-ohne-lora-kohle.png).
- **Änderung für den nächsten Versuch:** Ich habe mich auf den Stil der dramatischen Fotografien konzentriert, mit einem neuen, erfundenen Trigger-Wort (`lcnoir`), das das Modell nicht schon kennt. Das Trigger-Wort habe ich mit Hilfe von Claude (KI-Assistent) gefunden.

### Training 3 – lcnoir (finales LoRA)
- **Ziel:** den Stil der dramatischen Fotografien erzeugen und damit die Szenen, die ich im Modul Storytelling gemacht habe, per Prompt neu generieren.
- **Setup:** ca. 10 dunkle, filmische Fotos, Trigger `lcnoir`, 3000 Steps. Als Testbilder habe ich Szenen aus meiner Geschichte genommen. In ComfyUI habe ich die Checkpoints nach 2750 und 3000 Steps verwendet, Stärke 0.8.
- **Beobachtung:** Der Look (dunkel, Kontrast, Filmkorn) kommt gut durch. Bei sehr surrealen Prompts entstehen Fehler: Im Bild mit dem Steg erscheint eine riesige, halb durchsichtige Hand und unlesbarer Text im Wasser.

![Versuch mit Steg und Hand](outputs/versuch-steg-hand.png)

- **Fehler, den ich bemerkt habe:** Beim Bild der rennenden Elena (Titelbild) war der LoRA-Node zwar im Workflow, aber nicht mit dem KSampler verbunden. Das Bild zeigt also nur das Basismodell. Auch ein erster Test derselben Szene ([`outputs/versuch-rennen-ohne-lora.png`](outputs/versuch-rennen-ohne-lora.png)) ist ohne LoRA entstanden.

### Vergleich mit einem fremden LoRA
Die Spiegel-Szene habe ich zuerst mit dem LoRA eines Mitstudenten erzeugt (Stärke 0.8). Danach habe ich sie mit demselben Prompt und Seed mit meinem LoRA `lcnoir` neu generiert. Mit meinem LoRA wird das Bild deutlich dunkler und filmischer: tiefe Schatten, eine einzelne Lampe, Filmkorn, warme Rot-Orange-Töne – genau der Look aus meinem Dataset.

| Mit fremdem LoRA | Mit meinem LoRA (lcnoir) |
|---|---|
| ![Spiegel mit fremdem LoRA](outputs/vergleich-spiegel-fremdes-lora.png) | ![Spiegel mit meinem LoRA](outputs/resultat-1.png) |

`resultat-2` (Elena schwebend) ist ebenfalls mit dem fremden LoRA entstanden.

### Vorlage: Illustrationen aus dem Mentorat
Als Ausgangspunkt für die Szenen dienten meine Illustrationen aus dem Mentorat:

![Vorlage aus dem Mentorat](outputs/vorlage-illustration-storytelling.png)

---

## 5. Resultate & Workflow

**Ausgewählte Outputs:**

![Resultat 1: Elena vor dem zerbrochenen Spiegel (mit meinem LoRA)](outputs/resultat-1.png)
![Resultat 2: Elena schwebt, umwickelt von rotem Faden (mit dem fremden LoRA)](outputs/resultat-2.png)

**ComfyUI-Workflow:** [`workflows/workflow.json`](workflows/workflow.json) (Spiegel-Bild, mit meinem LoRA) · [`workflows/workflow-steg.json`](workflows/workflow-steg.json) (Steg-Bild, mit meinem LoRA, Checkpoint 2750)

![Screenshot des Workflows](workflows/workflow.png)

Aufbau: Z-Image Turbo (`z_image_turbo_bf16`) → LoRA mit «CargadorLoRAModeloSolo» (Stärke 0.8) → ModelSamplingAuraFlow → KSampler. Text-Encoder `qwen_3_4b` (Typ lumina2), VAE `ae`. KSampler: 8 Steps, CFG 0.5–0.7, Sampler `res_multistep`, Scheduler `simple`, Seed 10. Die Prompts sind lange, filmische Beschreibungen (z. B. «experimental surreal cinematic still, anamorphic widescreen, … scratched 16mm film texture, heavy grain, photorealistic»). Negativ-Prompt: «low quality, bad anatomy, extra digits, missing digits, extra limbs, missing limbs».

**Modell-Datei:** [Link zum LoRA, z. B. SWITCHdrive]

---

## 6. Learnings

- Mit nur 4 Bildern lernt ein LoRA meinen Zeichenstil nicht – es braucht mehr und verschiedene Bilder.
- Das Trigger-Wort sollte ein erfundenes Wort sein. Ein echtes Wort wie «Carboncillo» kennt das Modell schon.
- Der direkte Vergleich (gleicher Prompt, gleicher Seed, anderes LoRA) zeigt am besten, was mein LoRA wirklich verändert.
- In ComfyUI muss man prüfen, ob der LoRA-Node wirklich verbunden ist – sonst arbeitet man unbemerkt ohne LoRA.
- Bei sehr surrealen Prompts macht das Modell Fehler (Geisterhand, unlesbarer Text).

---

## Rechte

- Bildrechte am Dataset: Carboncillo: eigene Zeichnungen. lcnoir: Material Dritter (Fotos von Pinterest) – deshalb zeige ich nur einen kleinen Auszug des Datasets und lade die Originalbilder nicht hoch. Sombrateatro: [eigene Bilder / Material Dritter]
