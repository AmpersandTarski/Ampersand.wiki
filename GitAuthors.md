Huidige svn authors, te verkrijgen met
`svn log -q | awk -F '|' '/^r/ {sub("^ ", "", $2); sub(" $", "", $2); print $2" = "$2" <"$2">"}' | sort -u`
in de root van de respectievelijke svn working copies.

Ampersand:
Han_Joosten = hanjoosten <Han.Joosten@ordina.nl>
Oblosys = Oblosys <martijn@oblomov.com>
han_joosten = han_joosten <Han.Joosten@ordina.nl>
oblosys = Oblosys <martijn@oblomov.com>
sjcjoosten = sjcjoosten <bas.joosten@ou.nl>
stefjoosten = stefjoosten <stef.joosten@ou.nl>

gmi001 = gmi001 <gmi001>


Prototype:
EduW = EduW <EduW>
FerlonI = FerlonI <FerlonI>
JohanH = JohanH <JohanH>
LeonC = LeonC <LeonC>
MartijnS = MartijnS <MartijnS>
MichielS = MichielS <MichielS>
RichardtM = RichardtM <RichardtM>
RieksJ = RieksJ <RieksJ>
StefanH = StefanH <StefanH>
VisualSVN Server = VisualSVN Server <VisualSVN Server>
basj = basj <basj>
bhr = bhr <bhr>
gmi = gmi <gmi>
hanj = hanj <hanj>
sjo = stefjoosten <stef.joosten@ou.nl>
