Huidige svn authors, te verkrijgen met
    svn log -q | awk -F '|' '/^r/ {sub("^ ", "", $2); sub(" $", "", $2); print $2" = "$2" <"$2">"}' | sort -u
in de root van de respectievelijke svn working copies.

### Ampersand:
* _gmi001 = gmi001 <gmi001>_

* Han_Joosten = hanjoosten <Han.Joosten@ordina.nl>
* Oblosys = Oblosys <martijn@oblomov.com>
* han_joosten = han_joosten <Han.Joosten@ordina.nl>
* oblosys = Oblosys <martijn@oblomov.com>
* sjcjoosten = sjcjoosten <bas.joosten@ou.nl>
* stefjoosten = stefjoosten <stef.joosten@ou.nl>

### Prototype:
* _EduW = EduW <EduW>_
* _FerlonI = FerlonI <FerlonI>_
* _JohanH = JohanH <JohanH>_
* _LeonC = LeonC <LeonC>_
* _MichielS = MichielS <MichielS>_
* _RichardtM = RichardtM <RichardtM>_
* _RieksJ = RieksJ <RieksJ>_
* _StefanH = StefanH <StefanH>_
* _bhr = bhr <bhr>_
* _gmi = gmi <gmi>_

* sjo = stefjoosten <stef.joosten@ou.nl>
* MartijnS = Oblosys <martijn@oblomov.com>
* hanj = hanjoosten <Han.Joosten@ordina.nl>
* VisualSVN Server = hanjoosten <Han.Joosten@ordina.nl>
* basj = sjcjoosten <bas.joosten@ou.nl>
