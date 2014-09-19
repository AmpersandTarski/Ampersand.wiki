Huidige svn authors, te verkrijgen met

    svn log -q | awk -F '|' '/^r/ {sub("^ ", "", $2); sub(" $", "", $2); print $2" = "$2" <"$2">"}' | sort -u
in de root van de respectievelijke svn working copies.

Van allemaal een e-mailadres en, indien aanwezig, GitHub login.

## Thans bekende e-mail adressen

### Ampersand:
* _gmi001 = gmi001 <gerard.michels@ou.nl>_ (Gerard Michels)

### Prototype:
* _EduW = EduW <edu.walter@ordina.nl>_  (Edu Walter)
* _FerlonI = FerlonI <Ferlon.Illes@ordina.nl>_ (Ferlon Illes)
* _JohanH = JohanH <Johan.Heuvelman@ordina.nl>_ (Johan Heuvelman)
* _LeonC = LeonC <L.Chevalking@mitopics.nl>_ (Leon Chevalking)
* _MichielS = MichielS <Michiel.Stornebrink@tno.nl>_ (Michiel Stornebrink)
* _RichardtM = RichardtM <Richard.ter.Mors@ordina.nl>_ (Richard ter Mors)
* _RieksJ = RieksJ <Rieks.Joosten@tno.nl>_ (Rieks Joosten)
* _StefanH = StefanH <Stefan.Herschbach@ordina.nl>_ (Stefan Herschbach)
* _bhr = bhr <bastiaan.heeren@ou.nl>_ (Bastiaan Heeren)
* _gmi = gmi <gerard.michels@ou.nl>_ (Gerard Michels)

## Al bekend

    stefjoosten      = stefjoosten <stef.joosten@ou.nl> (Stef Joosten)
    sjo              = stefjoosten <stef.joosten@ou.nl>
    Han_Joosten      = hanjoosten <han.joosten@ordina.nl> (Han Joosten)
    han_joosten      = hanjoosten <han.joosten@ordina.nl>
    hanj             = hanjoosten <han.joosten@ordina.nl>
    VisualSVN Server = hanjoosten <han.joosten@ordina.nl>
    Oblosys          = Oblosys <martijn@oblomov.com> (Martijn Schrage)
    oblosys          = Oblosys <martijn@oblomov.com>
    MartijnS         = Oblosys <martijn@oblomov.com>
    sjcjoosten       = sjcjoosten <sjcjoosten@gmail.com> (Sebastiaan Joosten)
    basj             = sjcjoosten <sjcjoosten@gmail.com>
    bhr              = BastiaanHeeren <Bastiaan.Heeren@ou.nl> (Bastiaan Heeren)
    LeonC            = Leon Chevalking <leonchevalking@gmail.com> (Leon Chevalking)