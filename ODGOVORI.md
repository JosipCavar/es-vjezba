# Odgovori

## Zadatak 1

Green znači da klaster radi normalno, svi primarni i replica shardovi su aktivni. Yellow znači da primarni shardovi rade ali neki replica shardovi nisu dodijeljeni, što je normalno kad radimo na jednom nodu. Red znači da neki primarni shardovi nisu dostupni i podaci mogu biti izgubljeni ili nedostupni.

## Zadatak 2

Naslov je tipa text jer želimo da možemo pretraživati po dijelovima naslova, npr. ako unesemo samo jednu riječ iz naslova. Kad bi bio keyword morali bismo unijeti cijeli naslov točno kako piše.

Naslov.keyword postoji jer ponekad trebamo i točnu vrijednost naslova, npr. za sortiranje ili agregacije. Text polje se razbija na tokene pa se ne može koristiti za to.

Autor i zanr su keyword jer ih uvijek pretražujemo po točnoj vrijednosti. Nema smisla raditi full-text pretragu po autoru, ili znaš tačno ime autora ili ne.

Opis ne bi trebao biti keyword jer je to dug tekst i keyword polja nisu namijenjena za to. Osim toga ne bi mogli raditi pretragu po pojmovima unutar opisa.

## Zadatak 3

Pretraga "cuprija" pronalazi "Na Drini ćuprija" zbog asciifolding filtera koji pri unosu dokumenta pretvara "ćuprija" u token "cuprija". Kada pretražujemo s "cuprija" Elasticsearch traži isti token i pronalazi dokument jer su oba prošla kroz isti analyzer.

_score je broj koji pokazuje koliko je dokument relevantan za dati upit. Računa se po BM25 algoritmu koji uzima u obzir koliko puta se tražena riječ pojavljuje u polju i koliku je polje dugo. Zato se razlikuje među dokumentima, npr. kraći opis s istom riječju dobiva veći score jer je ta riječ "važnija" u kratkom tekstu nego u dugom.

## Zadatak 5

Tokeni za "Na Drini ćuprija": na, drini, cuprija

Lowercase filter pretvara sva slova u mala, znači "Drini" postaje "drini". Asciifolding zamjenjuje znakove s dijakriticima njihovim ASCII verzijama, znači "ć" postaje "c", "š" postaje "s" i sl. Razlika je u tome što lowercase radi samo s veličinom slova a asciifolding s posebnim znakovima.

Analyzer je bitan jer bez njega Elasticsearch bi tražio točnu vrijednost uključujući velika slova i dijakritike. Korisnik koji upiše "cuprija" nikad ne bi pronašao "ćuprija". Analyzer osigurava da i tekst pri unosu i upit pri pretrazi prođu kroz iste transformacije pa pretraga radi kako treba.

## Završni zadatak

Elasticsearch ima veliku prednost nad SQL LIKE '%tekst%' iz više razloga. LIKE skenira svaki red u tablici što je sporo na velikim podacima, dok Elasticsearch koristi invertirani indeks koji direktno pronalazi dokumente koji sadrže traženu riječ bez skeniranja svega. Uz to, Elasticsearch kroz analyzer može ignorirati dijakritike i velika slova, dok LIKE traži točan oblik teksta. Elasticsearch također rangira rezultate po relevantnosti kroz _score što SQL uopće ne podržava, korisnik dobiva najrelevantniji rezultat prvi. Na kraju, Elasticsearch se lako skalira horizontalno na više nodova i može pretraživati milijune dokumenata bez većeg gubitka performansi, dok SQL baze imaju problema s performansama kako podaci rastu.