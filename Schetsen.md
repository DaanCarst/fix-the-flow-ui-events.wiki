## Uitleg

Hieronder zal ik al mijn animatie & breakdown schetsen plaatsen met wat uitleg van hoe ik er bij ben gekomenen welke animaties ik er voor heb bedacht.

## 1 & 2

![](https://cdn.discordapp.com/attachments/793090681010257933/1064499686628667462/IMG_1237.jpg) 

### 1
De eerste was erg simpel en puur om even een begin te maken en te testen hoe alles werkt. Wat hier gebeurd is dat er on click de button groter en dan weer kleiner word. In de javascript heb ik dit gedaan met een simpele onclick.

### 2
In de tweede was ik van plan om wat meer te testen wat betreft het maken van de animatie, de bedoeling van de animatie hier is dat de knop een blokkerig rondje draait en vervolgens weer stil komt te staan. In de javascript heb ik deze ook gedaan met een simpele onclick.

## 3 & 4
![](https://cdn.discordapp.com/attachments/793090681010257933/1064499686158913646/IMG_1238.jpg)

### 3
De derde heb ik weer geprobeerd om een nieuwe animatie te maken, in deze animatie is het de bedoeling dat het naar boven beneden en naar links en rechts beweegt. Deze button had ik ook nog met een onclick in javascript gedaan.

### 4 
De vierde ben ik voor het eerst begonnen met een nieuw UI event namelijk dat de animatie afspeelt als je er over heen hovert, de animatie hier is dat hij simply gewoon naar boven en naar beneden gaat. Ik heb bij deze in de javascript dan dus iets anders gebruikt dat onclick namelijk hover.

## 5 & 6

![](https://cdn.discordapp.com/attachments/793090681010257933/1064499685672353842/IMG_1239.jpg)

### 5
Hier heb ik gewerkt aan een nieuw ui event namelijk mouseleave, de animatie die ik hier heb geprobeerd te maken is dat de kleur veranderd van de knop, wat er nu gebeurd is als de muis de knop verlaat springt hij van geel naar groen naar paars en weer terug naar geel. Hiermee had ik op het begin wat moeite om hem weer terug te krijgen naar de eerste kleur maar dat heb ik opgelost door gewoon de kleur op het einde van de animatie te zetten. In de javascript heb ik hier dus MouseLeave gebruikt zodat de animatie begint als de muis de knop heeft verlaten.

### 6 
Hier bij de zesde begint de animatie als er 2 keer word geklikt op de knop, de animatie die hier bijkomt is de button die simply naar boven en vervolgens weer naar beneden gaat. Eerst wist ik nie dat er bij UI events een double click functie was dus was het verassend om te zien dat het zo simpel was, hier heb ik dan dus in de code het ui event DBLClick gebruikt.

## 7, 8 & 9

![](https://cdn.discordapp.com/attachments/793090681010257933/1064499684359548948/IMG_1240.jpg)

### 7
Hier was ik in de maling genomen door Koop en vertelde hij mij dat iets moest maken met het UI event longpress...... die bestaat nie. Maar ondanks hij niet bestaat is het me toch gelukt om met behulp van internet een oplossing te vinden binnen 30 minuten. De animatie die hier afspeelt is dat hij met een rotate die meerdere keren word opgeroepen te jigglen. Op internet heb ik dus een functie gevonden die de animatie afspeelt nadat je hem 5 seconden heb ingedrukt. Dit gebeurd omdat op het begin van je press er een timer word gezet die de animatie activeert wanneer je m 5 seconden vast hebt gehouden. Hier heb ik dan dus op internet de functie zelf kunnen maken.

### 8 
Hier word de animatie getriggerd op het event van mouse in, dit houdt in dat de animatie afspeelt zodra een muis in het vakje komt. De animatie die hier word afgespeeld is dat de hoeken op en neer gaan en dus een jiggle effect geven. Dit heb ik dus in javascript gedaan met MouseEnter.

### 9
Hier was een animatie die hoorde er een animatie af te spelen zodra je op de telefoon het blokje aan raakten. Dit werkte uiteindelijk opeens niet meer. De animatie die hier dan zou komen was dat hij van kleur veranderd. Hier heb ik in javascript de code TouchStart gebruikt

## 10

![](https://cdn.discordapp.com/attachments/793090681010257933/1064499683986264084/IMG_1241.jpg\)

### 10
Hier heb ik het tegen overgestelde gaan van nummer 9, hier als je op je telefoon de knop loslaat dan begint de animatie aftespelen, de animatie hier is dat hij twee rondjes draait. Hier heb ik de code van TouchEnd gebruikt.