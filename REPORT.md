Deo zadatka nam je bio i da utvrdimo kako se ponasa DLT algoritam pod odredjenim uslovima:

algoritmi za 4 tacke:

tacke_:  ![Dont](https://github.com/AleksandarTheBoulderRankovic/PPGRBD/blob/master/ReportPhotos/tacke4/tacke.PNG)

naivni: ![stop](https://github.com/AleksandarTheBoulderRankovic/PPGRBD/blob/master/ReportPhotos/tacke4/Naivni.PNG)

DLT___:    ![me](https://github.com/AleksandarTheBoulderRankovic/PPGRBD/blob/master/ReportPhotos/tacke4/DLT.PNG)

modDLT: ![now](https://github.com/AleksandarTheBoulderRankovic/PPGRBD/blob/master/ReportPhotos/tacke4/normalizovaniDLT.PNG)

Za 4 tacke - svi algoritmi vracaju istu matricu - barem je tako u mom primeru ovde

algoritmi za 5 tacaka:

tacke_: ![I](https://github.com/AleksandarTheBoulderRankovic/PPGRBD/blob/master/ReportPhotos/tacke5/tacke.PNG)

naivni: ![m](https://github.com/AleksandarTheBoulderRankovic/PPGRBD/blob/master/ReportPhotos/tacke5/naivni.PNG)

DLT___:  ![having](https://github.com/AleksandarTheBoulderRankovic/PPGRBD/blob/master/ReportPhotos/tacke5/DLT.PNG) 

modDLT: ![such](https://github.com/AleksandarTheBoulderRankovic/PPGRBD/blob/master/ReportPhotos/tacke5/norm_DLT.PNG)

A kad radimo sa 5 tacaka - DLT i modifikovani DLT se razlikuju vec na drugoj decimali od naivnog - takodje se razlikuju i medjusobno

da li je DLT algoritam otporan na transformaciju koordinata?

za tacke_: ![a](https://github.com/AleksandarTheBoulderRankovic/PPGRBD/blob/master/ReportPhotos/tacke5/tacke.PNG)

rezultati: ![good Time! I'm having a ball!](https://github.com/AleksandarTheBoulderRankovic/PPGRBD/blob/master/ReportPhotos/TransformedDLT/DLTgreska.PNG)

prva matrica sa ove slike predstavlja matricu Tp.inv() * P * T gde je P matrica koja se dobije kada primenimo DLT algoritam na tacke koje su transformisane preko matrica T i Tp.

druga matrica je dobijena kada DLT primenimo na oreginalne tacke.

obe matrice smo skalirali tako da im se prva koordinata poklapa sa prvom koordinatom matrice dobijene naivnim algoritmom.

Dakle trebalo bi da budu iste matrice ali nisu i to je problem kod DLT algoritma... Zato koristimo modifikovani.

U zakljucku - bas je lep osecaj kad ti ispise sliku kako treba, svaki put me iznenadi sto zapravo nesto radi u mom kodu.