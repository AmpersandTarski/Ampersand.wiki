Huidige svn authors, te verkrijgen met

    svn log -q | awk -F '|' '/^r/ {sub("^ ", "", $2); sub(" $", "", $2); print $2" = "$2" <"$2">"}' | sort -u
in de root van de respectievelijke svn working copies.

Van allemaal een e-mailadres en, indien aanwezig, GitHub login.

## Nog nodig

### Ampersand:
* _gmi001 = gmi001 <gmi001@mail.com>_

### Prototype:
* _EduW = EduW <EduW@mail.com>_
* _FerlonI = FerlonI <FerlonI@mail.com>_
* _JohanH = JohanH <JohanH@mail.com>_
* _LeonC = LeonC <LeonC@mail.com>_
* _MichielS = MichielS <MichielS@mail.com>_
* _RichardtM = RichardtM <RichardtM@mail.com>_
* _RieksJ = RieksJ <RieksJ@mail.com>_
* _StefanH = StefanH <StefanH@mail.com>_
* _bhr = bhr <bhr@mail.com>_
* _gmi = gmi <gmi@mail.com>_

## Al bekend

### Ampersand:
* Han_Joosten = hanjoosten <Han.Joosten@ordina.nl>
* Oblosys = Oblosys <martijn@oblomov.com>
* han_joosten = hanjoosten <Han.Joosten@ordina.nl>
* oblosys = Oblosys <martijn@oblomov.com>
* sjcjoosten = sjcjoosten <sjcjoosten@gmail.com>
* stefjoosten = stefjoosten <stef.joosten@ou.nl>

### Prototype:
* sjo = stefjoosten <stef.joosten@ou.nl>
* MartijnS = Oblosys <martijn@oblomov.com>
* hanj = hanjoosten <Han.Joosten@ordina.nl>
* VisualSVN Server = hanjoosten <Han.Joosten@ordina.nl>
* basj = sjcjoosten <sjcjoosten@gmail.com>
