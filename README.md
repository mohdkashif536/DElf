#!/usr/bin/env python3
# -*- coding: utf-8 -*-

from fpdf import FPDF
from datetime import datetime

class PDF(FPDF):
    def header(self):
        if self.page_no() > 1:
            self.set_font('Helvetica', 'I', 10)
            self.cell(0, 10, 'DELF A1 Guide', 0, 0, 'L')
            self.cell(0, 10, f'Page {self.page_no()}', 0, 0, 'R')
            self.ln(12)

    def footer(self):
        self.set_y(-15)
        self.set_font('Helvetica', 'I', 8)
        self.cell(0, 10, f'© {datetime.now().year} – Tous droits réservés', 0, 0, 'C')

    def chapter_title(self, title):
        self.set_font('Helvetica', 'B', 16)
        self.set_fill_color(230, 230, 230)
        self.cell(0, 12, title, 0, 1, 'L', 1)
        self.ln(6)

    def section_title(self, title):
        self.set_font('Helvetica', 'B', 14)
        self.cell(0, 10, title, 0, 1, 'L')
        self.ln(4)

    def subsection_title(self, title):
        self.set_font('Helvetica', 'B', 12)
        self.cell(0, 8, title, 0, 1, 'L')
        self.ln(2)

    def body_text(self, text):
        self.set_font('Helvetica', '', 11)
        self.multi_cell(0, 6, text)
        self.ln(4)

    def add_class(self, class_num, title, content):
        self.add_page()
        self.section_title(f'CLASSE {class_num} : {title}')
        self.body_text(content)


# =============================================================================
# CONTENU DES MODULES
# =============================================================================

# --- MODULE 1 : Classes 1–8 (Foundations) ---
module1_intro = """
MODULE 1 : FONDATIONS (Classes 1–8)
Ce module couvre les bases : salutations, verbes être et avoir, famille, description, loisirs, routine, maison et questions simples.
"""

classes_module1 = {
    "1": "Greetings & Introductions",
    "2": "Alphabet, Numbers 0‑20, Articles",
    "3": "Family & Possession",
    "4": "Describing People – Adjectives",
    "5": "Hobbies & Likes/Dislikes",
    "6": "Daily Routine & Time",
    "7": "Home & Rooms (Il y a)",
    "8": "Asking Questions & Review"
}
# For Module 1 we only give an overview; the detailed quiz is included later.
module1_detail = """
Chaque classe introduit le vocabulaire et la grammaire essentiels.
Un quiz de 30 questions est fourni à la fin de ce module.
"""

# --- MODULE 2 : Classes 9–20 (My World & Daily Life) ---
module2_intro = """
MODULE 2 : MON QUOTIDIEN (Classes 9–20)
Ce module développe la vie quotidienne : nourriture, quantités, verbes vouloir/pouvoir/aller, futur proche, vêtements, météo, routine, verbes pronominaux, heure et date.
"""

# Detailed content for each class (as we have in the conversation)
class9 = """
OBJECTIFS : nommer les aliments, utiliser les articles partitifs (du, de la, de l', des), commander avec « Je voudrais ».

GRAMMAIRE – ARTICLES PARTITIFS
• du (masculin) : du pain
• de la (féminin) : de la confiture
• de l' (voyelle) : de l'eau
• des (pluriel) : des œufs

VOCABULAIRE : le pain, le beurre, la confiture, le fromage, les œufs, le café, le thé, le jus d'orange, l'eau, le lait, les céréales, le croissant.

EXPRESSIONS CLÉS :
- Qu'est-ce que tu prends ?
- Je voudrais…, s'il vous plaît.
- Pour le petit‑déjeuner…

EXERCICES :
1. Complétez avec du, de la, de l', des.
   a. Je bois ______ café.
   b. Elle mange ______ salade.
   c. Nous prenons ______ eau.
   d. Ils achètent ______ œufs.

RÉPONSES : a. du, b. de la, c. de l', d. des

2. Dialogue au restaurant : complétez.
   Client : Je voudrais ______ salade.
   Serveur : Nous avons ______ thon ou ______ poulet.
   Client : Je prends ______ poulet.

RÉPONSES : de la, du, du, du

LECTURE : « Marché des Capucins » – horaires et spécialités.

COMPRÉHENSION ORALE : dialogue au marché (achats de légumes).

EXPRESSION ORALE : jeu de rôle « au marché ».

PHONÉTIQUE : le e final non prononcé (dimanche) vs é final (surgelé).

DEVOIRS : écrire 4 phrases sur ce qu'on achète au marché.
"""

class10 = """
OBJECTIFS : conjuguer vouloir au singulier, employer « je voudrais », commander au restaurant.

GRAMMAIRE – VERBE VOULOIR
• je veux, tu veux, il/elle veut
• forme polie : je voudrais

VOCABULAIRE SUPPLÉMENTAIRE : une pizza, un sandwich, une salade, une glace, un gâteau, un chocolat chaud, une limonade.

EXPRESSIONS CLÉS :
- Qu'est-ce que tu veux ?
- Je ne veux pas de…

EXERCICES :
1. Conjuguez vouloir :
   a. Je ______ un sandwich.
   b. Tu ______ une pizza ?
   c. Elle ______ de l'eau.

RÉPONSES : a. veux, b. veux, c. veut

2. Forme négative :
   a. Je veux du pain → Je ne veux pas de pain.
   b. Tu veux de la confiture ? → Tu ne veux pas de confiture ?

3. Dialogue au café : complétez avec veux / veut / voudrais.

LECTURE : dialogue « À table ! » (café et eau).

COMPRÉHENSION ORALE : commande au restaurant (plat du jour).

EXPRESSION ORALE : jeu de rôle au restaurant.

DEVOIRS : écrire un dialogue client‑serveur (8‑10 lignes).
"""

class11 = """
OBJECTIFS : demander des quantités, employer « un kilo de », « beaucoup de », nombres 20‑100.

GRAMMAIRE – QUANTITÉS
Après une quantité, on utilise DE (pas du, de la, des) :
• un kilo de pommes
• un litre de lait
• une bouteille d'eau
• beaucoup de légumes
• un peu de sucre

NOMBRES 20‑100 : vingt, trente, quarante, cinquante, soixante, soixante‑dix, quatre‑vingts, quatre‑vingt‑dix, cent.
Règles : 21 = vingt et un, 71 = soixante et onze, 80 = quatre‑vingts, 81 = quatre‑vingt‑un.

VOCABULAIRE : fruits, légumes, contenants (kilo, litre, bouteille, paquet, barquette).

EXPRESSIONS :
- Combien coûte… ?
- Je voudrais un kilo de…
- Ça fait 10 euros.

EXERCICES :
1. Complétez avec de ou d' :
   a. un kilo ______ pommes → de
   b. une bouteille ______ eau → d'
   c. beaucoup ______ légumes → de

2. Faites des phrases (modèle : Il y a du lait dans une bouteille de lait).
3. Écrivez les nombres en français : 35, 48, 71, 84, 93.

LECTURE : liste de courses de Madame Martin.

COMPRÉHENSION ORALE : dialogue au marché (révision).

EXPRESSION ORALE : jeu de rôle au marché avec quantités.

DEVOIRS : écrire une liste de courses avec quantités et prix estimé.
"""

class12 = """
OBJECTIFS : conjuguer aller, indiquer un lieu, exprimer le futur proche.

GRAMMAIRE – VERBE ALLER
• je vais, tu vas, il/elle va, nous allons, vous allez, ils/elles vont
• prépositions : à (ville), au (masculin), à la (féminin), à l' (voyelle), aux (pluriel), chez (personne)
• moyens de transport : en voiture, en train, à vélo, à pied

FUTUR PROCHE : aller + infinitif (je vais manger, tu vas partir…)
Expressions de temps : demain, ce soir, la semaine prochaine.

VOCABULAIRE : lieux (gare, marché, boulangerie, pharmacie, cinéma, restaurant, plage), transports.

EXERCICES :
1. Conjuguez aller :
   a. Je ______ à Paris.
   b. Nous ______ au cinéma.
   c. Ils ______ à l'école.

RÉPONSES : vais, allons, vont

2. Choisissez la bonne préposition : au, à la, à l', aux, chez.
3. Mettez au futur proche :
   a. Demain, je (manger) ______ au restaurant. → vais manger
   b. Samedi, elle (acheter) ______ une robe. → va acheter

LECTURE : « Le week‑end de la famille Martin » (futur proche).

COMPRÉHENSION ORALE : commande au café.

EXPRESSION ORALE : parler de ses projets.

DEVOIRS : 6 phrases sur ses projets pour la semaine prochaine.
"""

class13 = """
OBJECTIFS : conjuguer pouvoir, inviter, accepter, refuser.

GRAMMAIRE – VERBE POUVOIR
• je peux, tu peux, il/elle peut, nous pouvons, vous pouvez, ils/elles peuvent

INVITATIONS
• Tu veux… ? / Tu peux… ? / Tu es libre… ?
• Accepter : Oui, avec plaisir ! D'accord !
• Refuser : Désolé(e), je ne peux pas. Je ne suis pas libre.
• Donner une raison : parce que je travaille / je suis malade.

VOCABULAIRE : activités (aller au cinéma, au restaurant, à une fête, faire une balade).

EXERCICES :
1. Conjuguez pouvoir :
   a. Je ne ______ pas venir.
   b. Tu ______ m'aider ?
   c. Nous ______ dîner ensemble.

RÉPONSES : peux, peux, pouvons

2. Dialogue d'invitation : complétez.

LECTURE : message d'invitation (anniversaire).

COMPRÉHENSION ORALE : message sur répondeur (proposition d'expo).

EXPRESSION ORALE : jeu de rôle « inviter un ami ».

DEVOIRS : écrire une invitation (40‑50 mots).
"""

class14 = """
OBJECTIFS : nommer les vêtements, accorder les adjectifs de couleur, utiliser les démonstratifs (ce, cet, cette, ces), décrire une tenue.

GRAMMAIRE – ADJECTIFS
• masculin → féminin : ajouter -e (grand/grande)
• cas particuliers : blanc/blanche, beau/belle, vieux/vieille
• couleurs invariables : marron, orange, beige
• démonstratifs : ce (masc.), cet (masc. + voyelle), cette (fém.), ces (plur.)

VOCABULAIRE : vêtements, accessoires, couleurs, matières, opinions (c'est beau / joli / moche).

EXERCICES :
1. Accordez :
   a. une robe (rouge) → rouge
   b. un pantalon (noir) → noir
   c. des chaussures (blanc) → blanches

2. Complétez avec ce, cet, cette, ces :
   a. ______ robe est jolie. → Cette
   b. ______ pantalon est grand. → Ce
   c. ______ chaussures sont confortables. → Ces

LECTURE : blog « Mes conseils de mode ».

COMPRÉHENSION ORALE : dialogue sur le choix d'une tenue.

EXPRESSION ORALE : décrire sa tenue du jour.

DEVOIRS : paragraphe sur sa tenue du jour.
"""

class15 = """
OBJECTIFS : parler de la météo, utiliser « il fait » et « il y a ».

GRAMMAIRE – MÉTÉO
• il fait + adjectif : il fait beau, chaud, froid
• il y a + nom : il y a du soleil, du vent, des nuages
• verbes : il pleut, il neige, il gèle

VOCABULAIRE : le soleil, la pluie, la neige, le vent, le brouillard, l'orage, la température, les degrés.
Saisons : le printemps, l'été, l'automne, l'hiver.

EXPRESSIONS :
- Quel temps fait-il ?
- Quelle température ?

EXERCICES :
1. Associez les expressions.
2. Complétez avec il fait ou il y a.
3. Synonymes/opposés.

LECTURE : bulletin météo.

COMPRÉHENSION ORALE : dialogues météo.

EXPRESSION ORALE : parler du temps et des activités.

DEVOIRS : écrire un bulletin météo pour sa ville.
"""

class16 = """
RÉVISION DU MODULE 2 (Classes 9‑15)

Activités de révision : exercices mixtes sur partitifs, vouloir, quantités, aller, futur, pouvoir, adjectifs, démonstratifs, météo.
Lecture : « Le week‑end de Sophie ».
Compréhension orale : dialogues de révision.
Expression orale : conversation sur les projets.
Devoirs : révision pour l'évaluation.
"""

# On continue avec les classes 17‑20 (déjà rédigées dans la conversation)
class17 = """
OBJECTIFS : conjuguer tous les verbes en -ER, utiliser le verbe FAIRE.

GRAMMAIRE – VERBES EN -ER
• je -e, tu -es, il -e, nous -ons, vous -ez, ils -ent
• verbes courants : parler, habiter, travailler, étudier, aimer, détester, regarder, écouter, manger, acheter, voyager, jouer

VERBE FAIRE
• je fais, tu fais, il fait, nous faisons, vous faites, ils font
• expressions : faire du sport, de la musique, du vélo, une promenade, les courses, la cuisine, le ménage
• faire vs jouer : faire de (sport), jouer à (sport d'équipe), jouer de (instrument)

VOCABULAIRE : activités quotidiennes.

EXERCICES :
1. Conjuguez les verbes en -ER.
2. Conjuguez faire.
3. Complétez avec faire ou jouer.

LECTURE : article sur les transports.

COMPRÉHENSION ORALE : activités à la maison.

EXPRESSION ORALE : parler de ses activités.

DEVOIRS : 8 phrases sur ses activités.
"""

class18 = """
OBJECTIFS : utiliser les verbes pronominaux, décrire sa routine, employer les verbes en -IR (finir, partir).

GRAMMAIRE – VERBES PRONOMINAUX
• se réveiller, se lever, se laver, se doucher, s'habiller, se coucher, se promener
• conjugaison : je me, tu te, il se, nous nous, vous vous, ils se

VERBES EN -IR
• type finir : je finis, tu finis, il finit, nous finissons, vous finissez, ils finissent
• type partir : je pars, tu pars, il part, nous partons, vous partez, ils partent

MOTS DE LIAISON : d'abord, ensuite, puis, après, enfin.

EXERCICES :
1. Conjuguez les verbes pronominaux.
2. Conjuguez finir et partir.
3. Remettez les actions dans l'ordre.

LECTURE : routine de Marie.

COMPRÉHENSION ORALE : routine d'Olivia, Nathan et Paul.

EXPRESSION ORALE : décrire sa routine.

DEVOIRS : paragraphe sur sa routine (6‑8 phrases).
"""

class19 = """
OBJECTIFS : dire l'heure, la date, les nombres 100+.

GRAMMAIRE – HEURE
• Il est une heure, deux heures…
• et quart, et demie, moins le quart
• 24h : quatorze heures, vingt heures trente
• prépositions : à (à 8h), du… au… (du lundi au vendredi)

DATE
• jours, mois
• le premier mai, le deux mai…
• en + mois, en + saison

NOMBRES 100+
• cent, deux cents, deux cent un, mille, deux mille, un million

EXERCICES :
1. Écrivez l'heure en français.
2. Écrivez la date en français.
3. Écrivez les nombres.
4. Complétez avec à, en, du… au.

LECTURE : emploi du temps de Pierre.

COMPRÉHENSION ORALE : dialogues sur l'heure.

EXPRESSION ORALE : demander/donner l'heure, la date.

DEVOIRS : 8 phrases sur son emploi du temps.
"""

class20 = """
ÉVALUATION DU MODULE 2

Compréhension orale (2 dialogues)
Compréhension écrite (texte « La semaine de Sarah »)
Grammaire et vocabulaire (10 sections)
Expression écrite (sujet au choix)
Expression orale (sujets de présentation)

Auto‑évaluation.
"""

# --- MODULE 3 (Classes 21–30) – Outline ---
module3_intro = """
MODULE 3 : SORTIR ET VOYAGER (Classes 21–30)
Thèmes : transports, directions, hôtel, restaurant, santé, passé composé, narration au passé.
"""

classes_module3 = {
    "21": "Transports et directions (1) – articles contractés",
    "22": "Transports et directions (2) – impératif",
    "23": "À l'hôtel – verbes PRENDRE et DEVOIR",
    "24": "Au restaurant – verbes en -IR et -RE",
    "25": "Le corps et la santé – verbe FAIRE",
    "26": "Passé composé avec avoir (régulier) + négation avancée",
    "27": "Passé composé avec avoir (irrégulier) + durée",
    "28": "Passé composé avec être + pronoms toniques + COI (lui, leur)",
    "29": "Mélange des temps + COD (le, la, les) + EN + Y",
    "30": "Évaluation du Module 3"
}
module3_detail = """
(Ce module est en cours de développement. Les classes suivront la même structure : objectifs, grammaire, vocabulaire, exercices, lecture, compréhension orale, expression orale, devoirs.)
"""

# --- MODULE 4 (Classes 31–40) – Outline ---
module4_intro = """
MODULE 4 : CONSOLIDATION ET PRÉPARATION À L'EXAMEN (Classes 31–40)
Révision générale de toute la grammaire A1, entraînement aux épreuves du DELF.
"""

classes_module4 = {
    "31": "Révision : identité, famille, descriptions + pronoms toniques",
    "32": "Révision : routine, hobbies, maison + COD (me, te, nous, vous)",
    "33": "Révision : nourriture, restaurants, passé + comparatifs",
    "34": "Révision : directions, transports, ville + nombres 100+",
    "35": "Blitz grammatical – tous les points manquants (savoir/connaître, inversion, etc.)",
    "36": "Atelier de compréhension orale (style DELF)",
    "37": "Atelier de compréhension écrite (style DELF)",
    "38": "Atelier d'expression écrite (carte postale, formulaire, message)",
    "39": "Simulation d'examen oral",
    "40": "Révision finale et aperçu du niveau A2"
}
module4_detail = """
(Ce module est en cours de développement. Il proposera des révisions intensives et des entraînements aux épreuves du DELF A1.)
"""

# --- QUIZ DU MODULE 1 ---
quiz_module1 = """
QUIZ DU MODULE 1 (30 questions)

1. Comment dit‑on « Hello » en français ?
   a) Au revoir   b) Bonjour   c) Salut   d) Bonsoir
Réponse : b

2. Comment dit‑on « Goodbye » ?
   a) Bonjour   b) Salut   c) Au revoir   d) À bientôt
Réponse : c

3. Quel pronom signifie « you » (singulier informel) ?
   a) Vous   b) Il   c) Tu   d) On
Réponse : c

4. Complétez : Je _______ français.
   a) es   b) est   c) suis   d) sommes
Réponse : c

5. Nous _______ en vacances.
   a) sommes   b) sont   c) es   d) suis
Réponse : a

6. Ils _______ italiens.
   a) sommes   b) êtes   c) est   d) sont
Réponse : d

7. Féminin de « grand » ?
   a) grands   b) grandes   c) grande   d) grand
Réponse : c

8. Marie est _______.
   a) beau   b) belle   c) beaux   d) belles
Réponse : b

9. Les garçons sont _______.
   a) intelligent   b) intelligente   c) intelligents   d) intelligentes
Réponse : c

10. J'_______ un frère.
    a) as   b) ai   c) a   d) avons
Réponse : b

11. Elles _______ deux chiens.
    a) ont   b) avons   c) as   d) a
Réponse : a

12. Tu _______ quel âge ?
    a) as   b) ai   c) a   d) avez
Réponse : a

13. « I am 25 years old » en français ?
    a) Je suis 25 ans   b) J'ai 25 âge   c) J'ai 25 ans   d) Je suis 25 âge
Réponse : c

14. C'est _______ livre intéressant.
    a) une   b) un   c) des   d) le
Réponse : b

15. Ce sont _______ amis.
    a) un   b) une   c) des   d) le
Réponse : c

16. J'aime _______ musique classique.
    a) le   b) la   c) l'   d) les
Réponse : b

17. _______ tour Eiffel est célèbre.
    a) Le   b) La   c) L'   d) Les
Réponse : b

18. Quelle phrase est correctement négative ?
    a) Je ne suis pas fatigué.   b) Je suis ne pas fatigué.   c) Je ne suis fatigué pas.   d) Je suis pas fatigué.
Réponse : a

19. « Nous avons un chat » à la forme négative :
    a) Nous n'avons pas un chat.   b) Nous ne avons pas de chat.   c) Nous n'avons pas de chat.   d) Nous ne avons pas un chat.
Réponse : c

20. Négation de « Il aime le sport » :
    a) Il ne aime pas le sport.   b) Il n'aime pas le sport.   c) Il aime ne pas le sport.   d) Il ne pas aime le sport.
Réponse : b

21. « my father » en français :
    a) ma père   b) mon père   c) mes père   d) notre père
Réponse : b

22. « my mother » :
    a) mon mère   b) ma mère   c) mes mère   d) notre mère
Réponse : b

23. « my parents » :
    a) mon parents   b) ma parents   c) mes parents   d) notre parents
Réponse : c

24. C'est _______ sac. (my bag)
    a) mon   b) ma   c) mes   d) notre
Réponse : a

25. Je _______ (parler) français.
    a) parle   b) parles   c) parlons   d) parlent
Réponse : a

26. Ils _______ (habiter) à Paris.
    a) habite   b) habites   c) habitons   d) habitent
Réponse : d

27. Nous _______ (manger) à midi.
    a) mange   b) manges   c) mangeons   d) mangent
Réponse : c

28. Formez une question avec est‑ce que : « Tu es professeur ? »
    a) Est‑ce que tu es professeur ?   b) Est‑ce que es‑tu professeur ?   c) Tu es est‑ce que professeur ?   d) Est‑ce tu es professeur ?
Réponse : a

29. Traduction de « She has blue eyes. »
    a) Elle a les yeux bleus.   b) Elle est les yeux bleus.   c) Elle a des yeux bleus.   d) Elle a le yeux bleu.
Réponse : a

30. Le frère de ma mère est mon _______.
    a) grand‑père   b) oncle   c) cousin   d) neveu
Réponse : b

Fin du quiz – corrigez vos réponses.
"""


# =============================================================================
# CONSTRUCTION DU PDF
# =============================================================================

pdf = PDF('P', 'mm', 'A4')
pdf.add_page()
pdf.set_auto_page_break(auto=True, margin=15)

# Page de titre
pdf.set_font('Helvetica', 'B', 24)
pdf.cell(0, 40, 'DELF A1', 0, 1, 'C')
pdf.set_font('Helvetica', 'B', 20)
pdf.cell(0, 10, 'Guide complet', 0, 1, 'C')
pdf.ln(20)
pdf.set_font('Helvetica', '', 12)
pdf.cell(0, 10, '40 classes pour maîtriser le français niveau A1', 0, 1, 'C')
pdf.cell(0, 10, 'Conforme au Cadre Européen Commun de Référence', 0, 1, 'C')
pdf.ln(30)
pdf.set_font('Helvetica', 'I', 12)
pdf.cell(0, 10, f'Édition {datetime.now().year}', 0, 1, 'C')

# Table des matières (simplifiée)
pdf.add_page()
pdf.chapter_title('TABLE DES MATIÈRES')
pdf.set_font('Helvetica', '', 12)
pdf.cell(0, 8, 'Module 1 : Fondations (Classes 1–8) ................................... 3', 0, 1)
pdf.cell(0, 8, 'Module 2 : Mon quotidien (Classes 9–20) ............................. 10', 0, 1)
pdf.cell(0, 8, 'Module 3 : Sortir et voyager (Classes 21–30) ........................ 30', 0, 1)
pdf.cell(0, 8, 'Module 4 : Consolidation et examen (Classes 31–40) ............. 40', 0, 1)
pdf.cell(0, 8, 'Quiz du Module 1 ................................................................ 50', 0, 1)

# --- MODULE 1 ---
pdf.add_page()
pdf.chapter_title(module1_intro.strip())
for num, titre in classes_module1.items():
    pdf.section_title(f'Classe {num} : {titre}')
pdf.body_text(module1_detail)

# --- MODULE 2 ---
pdf.add_page()
pdf.chapter_title(module2_intro.strip())
pdf.add_class('9', 'La nourriture (1) – articles partitifs', class9)
pdf.add_class('10', 'La nourriture (2) – verbe VOULOIR', class10)
pdf.add_class('11', 'Quantités et nombres 20‑100', class11)
pdf.add_class('12', 'Le verbe ALLER et le futur proche', class12)
pdf.add_class('13', 'Invitations – verbe POUVOIR', class13)
pdf.add_class('14', 'Vêtements, couleurs et démonstratifs', class14)
pdf.add_class('15', 'La météo', class15)
pdf.add_class('16', 'Révision du Module 2', class16)
pdf.add_class('17', 'Verbes en -ER (toutes personnes) et verbe FAIRE', class17)
pdf.add_class('18', 'Routine quotidienne – verbes pronominaux et -IR', class18)
pdf.add_class('19', 'L’heure, la date et les nombres 100+', class19)
pdf.add_class('20', 'Évaluation du Module 2', class20)

# --- MODULE 3 ---
pdf.add_page()
pdf.chapter_title(module3_intro.strip())
for num, titre in classes_module3.items():
    pdf.section_title(f'Classe {num} : {titre}')
pdf.body_text(module3_detail)

# --- MODULE 4 ---
pdf.add_page()
pdf.chapter_title(module4_intro.strip())
for num, titre in classes_module4.items():
    pdf.section_title(f'Classe {num} : {titre}')
pdf.body_text(module4_detail)

# --- QUIZ MODULE 1 ---
pdf.add_page()
pdf.chapter_title('QUIZ DU MODULE 1')
pdf.body_text(quiz_module1)

# Sauvegarde
pdf.output('DELF_A1_Guide.pdf')
print("PDF généré avec succès : DELF_A1_Guide.pdf")
