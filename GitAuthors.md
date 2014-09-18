Huidige svn authors, te verkrijgen met

    svn log -q | awk -F '|' '/^r/ {sub("^ ", "", $2); sub(" $", "", $2); print $2" = "$2" <"$2">"}' | sort -u
in de root van de respectievelijke svn working copies.

Van allemaal een e-mailadres en, indien aanwezig, GitHub login.

## Thans bekende e-mail adressen

### Ampersand:
* _gmi001 = gmi001 <gerard.michels@ou.nl>_

### Prototype:
* _EduW = EduW <edu.walter@ordina.nl>_
* _FerlonI = FerlonI <Ferlon.Illes@ordina.nl>_
* _JohanH = JohanH <Johan.Heuvelman@ordina.nl>_
* _LeonC = LeonC <L.Chevalking@mitopics.nl>_
* _MichielS = MichielS <Michiel.Stornebrink@tno.nl>_
* _RichardtM = RichardtM <Richard.ter.Mors@ordina.nl>_
* _RieksJ = RieksJ <Rieks.Joosten@tno.nl>_
* _StefanH = StefanH <Stefan.Herschbach@ordina.nl>_
* _bhr = bhr <bastiaan.heeren@ou.nl>_
* _gmi = gmi <gerard.michels@ou.nl>_

## Al bekend

    stefjoosten      = stefjoosten <stef.joosten@ou.nl>
    sjo              = stefjoosten <stef.joosten@ou.nl>
    Han_Joosten      = hanjoosten <han.joosten@ordina.nl>
    han_joosten      = hanjoosten <han.joosten@ordina.nl>
    hanj             = hanjoosten <han.joosten@ordina.nl>
    VisualSVN Server = hanjoosten <han.joosten@ordina.nl>
    Oblosys          = Oblosys <martijn@oblomov.com>
    oblosys          = Oblosys <martijn@oblomov.com>
    MartijnS         = Oblosys <martijn@oblomov.com>
    sjcjoosten       = sjcjoosten <sjcjoosten@gmail.com>
    basj             = sjcjoosten <sjcjoosten@gmail.com>
    bhr              = BastiaanHeeren <Bastiaan.Heeren@ou.nl>
    LeonC            = Leon Chevalking <leonchevalking@gmail.com>