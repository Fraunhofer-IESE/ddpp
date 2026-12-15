---
title: "ddpp | Decentralized Data Privacy Protocol"
description: "Fraunhofer IESE und die Universität des Saarlandes entwickeln ein dezentrales Protokoll für Datenschutzeinstellungen."
lang: de
---

# ddpp – Decentralized Data Privacy Protocol

„Welche meiner Apps dürfen meinen Standort für Werbung nutzen?“ Wer das herausfinden möchte, muss heute jede App einzeln öffnen. Die eine führt die Auswahl unter „Standort“, die nächste unter „Personalisierung“. Selbst wenn die eigene Entscheidung längst feststeht, kostet es Zeit, die passende Einstellung zu finden. Und wer seine Meinung ändert, fängt wieder von vorne an.

Im Forschungsprojekt **ddpp** entwickeln das Fraunhofer IESE und die Universität des Saarlandes eine Möglichkeit, solche Entscheidungen für mehrere Websites und Apps an einem Ort zu verwalten. Dort soll man sehen können, was man erlaubt hat, für welche Dienste eine Entscheidung gilt und wo man etwas ändern kann.

## <img src="./assets/images/fire-solid.svg" alt="" height="22"> Eine Entscheidung, die mehrere Dienste verstehen

Angenommen, Alice möchte keine Werbung erhalten, die auf ihren persönlichen Daten beruht. Heute muss sie beim Online-Shop angeben, ob er ihre Einkäufe für Werbeangebote auswerten darf. In ihrer Navigations-App muss sie separat entscheiden, ob sie Werbung passend zu ihrem Standort sehen möchte. Für Alice geht es beide Male um dasselbe: Sie möchte selbst bestimmen, ob ihre Daten für Werbung verwendet werden.

Mit ddpp soll Alice diesen Wunsch als Regel in ihrer persönlichen Datenschutzverwaltung hinterlegen können. Teilnehmende Dienste sollen erkennen, welche ihrer Einstellungen unter die Regel fallen. So könnte Alice standortbezogene Werbung ablehnen und auf dem Heimweg trotzdem ihren Standort mit einer Freundin teilen. Entscheidend ist also, wofür die App den Standort verwendet.

## Wie könnte das im Alltag aussehen?

Zwei erste Entwürfe der Bedienoberfläche zeigen, wie man den Überblick behalten könnte. Im ersten Bild steht neben jeder Regel, wie viele Dienste sie betrifft. Neben der Verwendung für bestimmte Zwecke lassen sich auch Bedingungen festlegen, etwa dass ein Dienst den Standort nur während der Nutzung der App verwenden darf.

[![Entwurf der persönlichen Datenschutzverwaltung mit Regeln zur Datenverwendung und der Zahl der jeweils betroffenen Dienste.](./assets/images/p4-praeferenzen.png)](./assets/images/p4-praeferenzen.png)

Das zweite Bild zeigt, was nach einer Änderung passiert. Beim Beispiel-Shop „ShopNow“ ist die Einstellung bereits abgeglichen. Bei „TechMarket“ steht der Abgleich noch aus. Alice könnte also an einer Stelle nachsehen, welche Dienste ihre aktuelle Entscheidung erhalten haben. Jeder Dienst ist dafür verantwortlich, sie bei der Verwendung der Daten umzusetzen.

[![Diensteliste mit abgeschlossenem Abgleich bei ShopNow und ausstehendem Abgleich bei TechMarket.](./assets/images/p4-dienste.png)](./assets/images/p4-dienste.png)

## <img src="./assets/images/toolbox-solid.svg" alt="" height="22"> Wer verwaltet meine Einstellungen?

Alice soll selbst wählen können, wem sie ihre Einstellungen anvertraut. Sie könnte dafür das Angebot eines Anbieters nutzen. Wer die Verwaltung lieber selbst betreibt, soll das ebenfalls tun können. Damit in beiden Fällen dieselben Websites und Apps erreichbar sind, braucht es gemeinsame Regeln für den Austausch. Genau diese Regeln beschreibt das geplante offene Protokoll **ddpp**. Übermittelt wird beispielsweise die Entscheidung zur standortbezogenen Werbung. Die Standortdaten selbst braucht die persönliche Verwaltung dafür nicht.

Die Abbildung zeigt beide Möglichkeiten. Links nutzt Alice einen Anbieter, rechts betreibt Bob seine Verwaltung selbst. Die persönliche Datenschutzverwaltung von Alice oder Bob heißt im Projekt *Personal Privacy Preferences Place*, kurz **P4**. In der Mitte stehen die digitalen Dienste. Sie können ihre Einstellungen selbst mit der persönlichen Verwaltung abgleichen oder dafür einen Softwarebaustein einsetzen, den das Projekt *Privacy Preferences Place* (**P3**) nennt.

[![Alice und Bob verwalten ihre Einstellungen an unterschiedlichen Orten. Beide können ihre Entscheidungen über ddpp mit denselben digitalen Diensten abgleichen.](./assets/images/ddpp-protokoll.png)](./assets/images/ddpp-protokoll.png)

### Was passiert mit Ausnahmen und späteren Änderungen?

Alice könnte einem einzelnen Dienst eine Nutzung für begrenzte Zeit erlauben, etwa für 30 Tage. Ihre persönliche Verwaltung könnte die Frist vormerken und dem Dienst anschließend den Widerruf mitteilen. Ändert Alice eine Einstellung direkt beim Dienst, soll diese Änderung auch in ihrer persönlichen Übersicht erscheinen. Möchte der Dienst die Daten später für einen weiteren Zweck verwenden, braucht Alice verständliche Informationen darüber, was sich gegenüber ihrer bisherigen Entscheidung ändern würde.

## <img src="./assets/images/bullseye-solid.svg" alt="" height="22"> Unsere Forschungsfragen

Damit eine Entscheidung wie die von Alice bei mehreren Diensten wirksam werden kann, müssen die Dienste sie gleich verstehen und Änderungen sicher austauschen können. Für Alice muss erkennbar sein, welche Folgen ihre Auswahl hat. Daraus ergeben sich für das Projekt acht Forschungsfragen.

- **Sicherheit und Vertrauenswürdigkeit:** Wie lässt sich ein sicherer und vertrauenswürdiger Austausch von Datenschutzpräferenzen zwischen unabhängig betriebenen P3- und P4-Komponenten gewährleisten?

- **Recht:** Welche rechtlichen Anforderungen ergeben sich aus der dienstübergreifenden Verwaltung und Umsetzung von Datenschutzpräferenzen?

- **Technische Interoperabilität:** Wie lässt sich sicherstellen, dass unabhängig entwickelte P3- und P4-Komponenten Änderungen an Datenschutzpräferenzen konsistent synchronisieren?

- **Nutzbarkeit:** Wie muss P4 Regeln und Ausnahmen darstellen, damit Nutzende nachvollziehen können, wie sich deren Änderungen auf die Datenschutzeinstellungen einzelner Dienste auswirken?

- **Integration und Adaptierbarkeit:** Wie lassen sich heterogene digitale Dienste mit ihren bestehenden Datenschutzmechanismen in das ddpp-Ökosystem integrieren?

- **Wirtschaftlichkeit:** Welche wirtschaftlichen Anreize fördern die Anbindung digitaler Dienste an ddpp, und welche Geschäftsmodelle ermöglichen einen nachhaltigen Betrieb des Ökosystems?

- **Semantische Interoperabilität:** Wie lässt sich eine allgemeine Datenschutzpräferenz auf unterschiedlich bezeichnete Datenschutzoptionen verschiedener Dienste abbilden, ohne ihre Bedeutung zu verändern?

- **Konfliktmanagement:** Wie lassen sich Konflikte zwischen Datenschutzpräferenzen der Nutzenden und den Anforderungen digitaler Dienste erkennen und auflösen?

### Was im Projekt entsteht

Von **Juli 2026 bis Juni 2029** entwickelt das Projektteam die gemeinsamen Regeln und erprobt sie mit ersten Softwareumsetzungen. In Tests mit unabhängig entwickelten Anwendungen will das Team prüfen, ob diese dieselbe Entscheidung gleich verstehen und Änderungen zuverlässig weitergeben. Zentrale Softwarekomponenten sollen als Open Source veröffentlicht werden.

## <img src="./assets/images/team.svg" alt="" height="22"> Projektpartner und Kontakt

### Geförderte Partner

[<img src="./assets/images/IESE.png" alt="Fraunhofer IESE" width="150">](https://www.iese.fraunhofer.de/)

Das **Fraunhofer IESE** leitet das Projekt und entwickelt das ddpp-Protokoll. Das Team entwickelt und erprobt, wie Websites und Apps die Entscheidungen ihrer Nutzerinnen und Nutzer sicher austauschen können. Dabei untersucht es auch, wie Anbieter ihre bestehenden Datenschutzeinstellungen an ddpp anbinden können.

**IESE-Team:** [Dr. Frank Elberzhager](https://www.linkedin.com/in/frank-elberzhager/), [Denis Feth](https://www.linkedin.com/in/denis-feth/), [Arghavan Hosseinzadeh](https://www.linkedin.com/in/arghavan-hosseinzadeh/), [Jessica Chwalek](https://www.linkedin.com/in/jessica-chwalek/), [Stefanie Ludborzs](https://www.linkedin.com/in/stefanie-ludborzs-b704a7189/), Matthias Gerbershagen, [Patrick Müller](https://www.linkedin.com/in/pamuio/), [Raghad Matar](https://www.linkedin.com/in/raghad-matar/)

[<img src="./assets/images/UdS.png" alt="Universität des Saarlandes" width="150">](https://www.uni-saarland.de/)

Der **Lehrstuhl für Rechtsinformatik der Universität des Saarlandes (UdS)** untersucht, wie Menschen ihre Datenschutzrechte über mehrere Dienste hinweg ausüben können. Eine zentrale Frage ist, wann eine hinterlegte Präferenz als informierte Einwilligung gelten kann und wie sich ein späterer Widerruf abbilden lässt. Das Team übersetzt die rechtlichen Anforderungen gemeinsam mit dem Fraunhofer IESE in Regeln für das Protokoll und prüft, wie diese Regeln in der Praxis umgesetzt werden.

**UdS-Team:** [Prof. Dr. Christoph Sorge](https://www.linkedin.com/in/christoph-sorge-0b6b3b13/), [Johannes Hoffmann](https://www.linkedin.com/in/johanneshoffmann98/), Katharina Luise Schilke, Julia Garibjan

### Verbraucherperspektive im Projekt

[ConPolicy – Institut für Verbraucherpolitik](https://www.conpolicy.de/) wirkt im Unterauftrag an ddpp mit. Das Institut untersucht, welche Anforderungen Verbraucherinnen und Verbraucher an die Verwaltung ihrer Datenschutzeinstellungen stellen, und bringt diese in die Gestaltung der persönlichen Datenschutzverwaltung ein. In der Erprobung prüft ConPolicy, ob Nutzende erkennen, für welche Dienste ihre Regeln gelten und wie sich Ausnahmen auswirken.

**Kontakt zum Projektteam:** [ddpp@iese.fhg.de](mailto:ddpp@iese.fhg.de)

### Assoziierte Datenschutzbehörden

- [Die Bundesbeauftragte für den Datenschutz und die Informationsfreiheit](https://www.bfdi.bund.de/)
- [Der Landesbeauftragte für den Datenschutz und die Informationsfreiheit Baden-Württemberg](https://www.baden-wuerttemberg.datenschutz.de/)
- [Der Landesbeauftragte für den Datenschutz und die Informationsfreiheit Rheinland-Pfalz](https://www.datenschutz.rlp.de/)
- [Unabhängiges Landeszentrum für Datenschutz Schleswig-Holstein](https://www.datenschutzzentrum.de/)
- [Unabhängiges Datenschutzzentrum Saarland](https://www.datenschutz.saarland.de/)

### Assoziierte Industrie- und Praxispartner

- [BARMER](https://www.barmer.de)
- [CARUSO Dataplace](https://www.caruso-dataplace.com)
- [DIN-Verbraucherrat](https://www.din.de/de/ueber-normen-und-standards/nutzen-fuer-den-verbraucher/verbraucherrat/ueber-uns)
- [DutyPay](https://www.dutypay.eu/de-DE/)
- [FEMNA Health](https://femna.de)
- [Gira.Group](https://www.gira.group)
- [honic](https://honic.eu)
- [HYPERTEGRITY](https://www.hypertegrity.de)
- [Insiders Technologies](https://insiders-technologies.com)
- [MLL Münchner Leukämielabor](https://www.mll.com)
- [OTTO](https://www.otto.de)
- [Pandata](https://www.pandata.de/de)
- [Pfizer](https://www.pfizer.de)
- [Smart Village Solutions](https://smart-village.solutions)

## <img src="./assets/images/smile.svg" alt="" height="22"> Förderung

Das Bundesministerium für Forschung, Technologie und Raumfahrt fördert das Projekt ddpp. Das Förderkennzeichen lautet **16KIS2736K**.

![Förderlogo des Bundesministeriums für Forschung, Technologie und Raumfahrt](./assets/images/bmftr_foerderlogo.jpg)

## <img src="./assets/images/legal.svg" alt="" height="22"> Rechtliche Hinweise

© 2026 Fraunhofer IESE und Universität des Saarlandes. 

Die hier veröffentlichten Projektinhalte stehen unter der Lizenz [Creative Commons Namensnennung 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/deed.de). <img src="./assets/images/cc.svg" alt="" height="20"> <img src="./assets/images/by.svg" alt="" height="20">

[Impressum](https://www.iese.fraunhofer.de/de/impressum.html) · [Datenschutzerklärung des Fraunhofer IESE](https://www.iese.fraunhofer.de/de/datenschutzerklaerung.html) · [Datenschutzerklärung von GitHub](https://docs.github.com/de/site-policy/privacy-policies/github-privacy-statement)
