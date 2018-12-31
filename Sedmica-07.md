U sedmoj sedmici, zaključno sa 31. decembrom 2018, projekat je dopunjen na sledeći način:
* kompletirani događaji miša:
  * može se njime igrati paralelno sa tastaturom,
* konačno definisani staza i cilj igre:
  * učitavanje staze iz datoteke i njeno postavljanje na scenu,
  * pravljenje matrice i cele mehanike sudara (kolizija) na osnovu staze,
  * formulacija čitavog gejmpleja zasnovana na stanju igre,
* ubačen ispis teksta pomoću bitmapa:
  * FPS, štoperica, poruke o stanju, čuvanju i čitanju igre,
* dodate teksture i propratna pozadina scene:
  * upotreba GLU-ovih quadric objekata za teksturiranje,
  * upotreba biblioteke SOIL za učitavanje tekstura.

Od detalja manje bitnih za suštinu projekta, odrađeno je i ovo:
* izbačen ikosaedarski režim iscrtavanja,
* ubačeno započinjanje i restartovanje igre,
* dorađeno čuvanje u skladu sa izmenama,
* provera grešaka i oslobađanje resursa,
* ubačeno drugo svetlo, pa su sad dva reflektora,
* animiran pad kako bi bio zanimljiviji.

Ovime je u potpunosti ispunjena zamisao o izgledu i strukturi projekta, pa se ove sedmice on proglašava završenim. Nažalost, sudari nisu najsavršeniji, pa tako na ćoškovima i uopšteno ivicama prepreka dolazi do presecanja strana prepreke i površine klikera, ali ovo se pokazalo kao napredan koncept za savladavanje, tako da, usled vremenskog ograničenja, nije sasvim rešeno. Dalje ideje za doradu, ako se ikada ukaže prilika da ovaj prototip postane stvarna igrica:
* rešavanje problematičnih preklapanja prilikom sudara,
* dodavanja nekih artefakata ili novčića za skupljanje poena,
* postojanje više matrica u datoteci, samim tim i više nivoa.

Završno stanje programa nakon sedme sedmice:

[[https://github.com/MATF-RG18/RG31-klikerche/blob/master/slike/07_(2018-12-31).gif|alt=Gif za sedmu sedmicu|height=500px]]
