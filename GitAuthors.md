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

    stefjoosten      = stefjoosten <stef.joosten@ou.nl>
    sjo              = stefjoosten <stef.joosten@ou.nl>
    Han_Joosten      = hanjoosten <han.joosten.han@gmail.com>
    han_joosten      = hanjoosten <han.joosten.han@gmail.com>
    hanj             = hanjoosten <han.joosten.han@gmail.com>
    VisualSVN Server = hanjoosten <han.joosten.han@gmail.com>
    Oblosys          = Oblosys <martijn@oblomov.com>
    oblosys          = Oblosys <martijn@oblomov.com>
    MartijnS         = Oblosys <martijn@oblomov.com>
    sjcjoosten       = sjcjoosten <sjcjoosten@gmail.com>
    basj             = sjcjoosten <sjcjoosten@gmail.com>
    bhr              = BastiaanHeeren <Bastiaan.Heeren@ou.nl>
    LeonC            = Leon Chevalking <leonchevalking@gmail.com>