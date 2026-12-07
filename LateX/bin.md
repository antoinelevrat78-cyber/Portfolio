\clearpage
\begingroup
\small
\projecthead{Projet 06 / 13}{Optimisation sous contraintes PDE}
\projectmeta{Co-auteur avec le professeur Grégoire Allaire, École Polytechnique}
{Août 2026}
\subsection*{Objectif}
Transformer les notes manuscrites d'un cours de Master 2 en une référence
numérique rigoureuse, claire et prête à être diffusée.
\subsection*{Méthode}
\begin{compactitems}
  \item Transcription et formalisation de 77 pages sur l'analyse convexe, le
  calcul des variations, les états adjoints et les algorithmes d'optimisation
  (gradient projeté, Newton, Uzawa).
  \item Mise en forme de démonstrations et formulations variationnelles pour
  des EDP elliptiques, paraboliques et hyperboliques, le contrôle optimal et
  l'assimilation de données.
  \item Relectures itératives et révisions techniques avec le professeur
  Grégoire Allaire ; publication sur HAL (hal-05719433).
\end{compactitems}
\subsection*{Outils et logiciels}
LaTeX, BibTeX, composition mathématique, HAL Open Science.
\subsection*{Résultats}
Publication en accès ouvert d'un support de 77 pages destiné aux étudiants de
Master 2 de l'Institut Polytechnique de Paris et de Sorbonne Université.

\endgroup

\clearpage
\begingroup
\small
\projecthead{Projet 08 / 13}{Solveur de Helmholtz 2D par éléments de frontière}
\projectmeta{Projet académique en équipe \textbar\ Diffraction d'ondes}{Automne 2025}
\subsection*{Objectif}
Résoudre efficacement la diffraction d'une onde en réduisant les coûts mémoire
et calcul des systèmes denses de la méthode des éléments de frontière.
\equationline{\Delta u^s+k^2u^s=0\ \text{dans }\Omega^+,\qquad
u^s=-u^{\mathrm{inc}}\ \text{sur }\Gamma}
\subsection*{Méthode}
\begin{compactitems}
  \item Assemblage de Galerkin, quadrature de Gauss--Legendre et traitement
  semi-analytique des singularités de la fonction de Green.
  \item Comparaison SVD et approximation croisée adaptative (ACA) ; choix de
  l'ACA partielle et de GMRES.
  \item Arbres spatiaux, partitionnement équilibré et critère d'admissibilité
  pour accélérer assemblage et résolution.
  \item Extension du disque à des géométries carrées, elliptiques et non
  convexes ; visualisation jusqu'à 20\,000 triangles.
\end{compactitems}
\subsection*{Outils et logiciels}
Python, NumPy, SciPy, Matplotlib, VIZIR4 (INRIA).
\subsection*{Résultats}
À \(N=1\,600\), mémoire ramenée à 12,43\,\% de la représentation dense ;
assemblage matriciel accéléré de plus de 10 fois, avec précision conservée
par rapport aux solutions analytiques.
\projectfigure{../Project_4/Project_3/Pictures/fig_1_2d_wave_diffraction_square_geometry.png}
{Champ d'onde diffracté autour de géométries d'obstacles 2D.}
\endgroup

\clearpage
\begingroup
\small
\projecthead{Projet 09 / 13}{Homogénéisation périodique par éléments finis}
\projectmeta{Projet académique}{2025}
\subsection*{Objectif}
Implémenter un solveur éléments finis 2D pour des EDP à coefficients
périodiques oscillants et comparer l'échelle microscopique au modèle
homogénéisé macroscopique.
\subsection*{Méthode}
\begin{compactitems}
  \item Développement d'un solveur P1 prenant en charge les conditions aux
  limites de Dirichlet, Neumann et périodiques au moyen de matrices de projection.
  \item Vérification sur solutions analytiques et calcul des correcteurs de
  cellule pour construire le tenseur de diffusion effectif.
  \item Comparaison des solutions oscillantes \(u_\varepsilon\) et
  homogénéisées \(u_0\) en normes \(L^2\) et \(H^1\), pour plusieurs
  valeurs de \(\varepsilon\).
\end{compactitems}
\subsection*{Outils et logiciels}
MATLAB, méthode des éléments finis.
\subsection*{Résultats}
Coefficient effectif numérique \(A_{\mathrm{eff},11}\approx1{,}7765\),
proche de la valeur théorique \(\sqrt{3}\approx1{,}7321\), et confirmation
de la convergence asymptotique lorsque \(\varepsilon\) tend vers zéro.
\projectfigure{../Project_4/Project_4/Pictures/fig_1_3d_periodic_fem_solution.png}
{Solution éléments finis 3D utilisée pour vérifier l'homogénéisation périodique.}
\endgroup

\clearpage
\begingroup
\small
\projecthead{Projet 10 / 13}{Énergie démagnétisante et simulation iLLG}
\projectmeta{Projet personnel de recherche indépendante}{Été 2025}
\subsection*{Objectif}
Calculer l'énergie démagnétisante de matériaux ferromagnétiques et développer
un solveur pour la dynamique inertielle ultrarapide de l'aimantation.
\subsection*{Méthode}
\begin{compactitems}
  \item Implémentation de la méthode d'Arrar et Boulmezaoud : harmoniques
  sphériques 4D, polynômes de Chebyshev itératifs et quadrature de Gauss--Legendre.
  \item Validation sur la sphère unité, puis schéma semi-implicite 1D aux
  différences finies pour l'équation inertielle de Landau--Lifshitz--Gilbert
  avec conditions de Neumann.
  \item Étude de stabilité, sensibilité à la discrétisation et conservation
  de la norme d'aimantation.
\end{compactitems}
\subsection*{Outils et logiciels}
Python, NumPy, SciPy, Matplotlib.
\subsection*{Résultats}
\begin{compactitems}
  \item Énergie en accord à six décimales avec la référence publiée
  (\(0{,}0769663\) contre \(0{,}07696625\)).
  \item Prototype iLLG fonctionnel et limites de stabilité des schémas
  identifiées.
\end{compactitems}

\endgroup

\clearpage
\begingroup
\small
\projecthead{Projet 11 / 13}{Approximation de la diffraction par optique géométrique}
\projectmeta{Projet académique en équipe}{2026}
\subsection*{Objectif}
Approcher la diffraction 2D à haute fréquence autour d'un obstacle convexe et
valider la précision avec une référence éléments finis d'ordre élevé.
\subsection*{Méthode}
\begin{compactitems}
  \item Lancer de rayons pour calculer les réflexions, résoudre l'équation
  eikonale de la phase \(S\) et l'équation de transport de l'amplitude \(a_0\).
  \item Solveur de référence FreeFem++ avec couche parfaitement adaptée et
  éléments P4 pour limiter la pollution numérique.
  \item Couplage Python/FreeFem++ via pyff et visualisation des champs,
  rayons et erreurs dans ParaView.
\end{compactitems}
\subsection*{Outils et logiciels}
Python, pyff, FreeFem++, ParaView.
\subsection*{Résultats}
\begin{compactitems}
  \item Erreur relative \(L^2\) ramenée de 5,17\,\% à 3,98\,\% entre
  \(k=10\) et \(k=20\), cohérente avec l'ordre théorique \(O(k^{-1})\).
  \item Caractérisation des limites de l'optique géométrique en zone d'ombre
  et de la pollution FEM à grand nombre d'onde.
\end{compactitems}
\projectfigure{../Project_4/Project_6/Pictures/fig_2_geometrical_optics_wave_solution_k10.png}
{Champ diffracté approché par optique géométrique pour \(k=10\).}
\endgroup

\clearpage
\begingroup
\small
\projecthead{Projet 12 / 13}{Preuve et visualisation du théorème de Sard}
\projectmeta{Projet académique en équipe \textbar\ Licence 3 Mathématiques}
{Printemps 2025}
\subsection*{Objectif}
Étudier et illustrer le théorème de Sard : l'ensemble des valeurs critiques
d'une fonction suffisamment régulière est de mesure de Lebesgue nulle.
\subsection*{Méthode}
\begin{compactitems}
  \item Construction d'une démonstration par récurrence sur la dimension et
  étude des sous-ensembles de points critiques.
  \item Mobilisation du théorème de Taylor avec reste intégral, de Fubini, du
  théorème des fonctions implicites et du théorème d'inversion locale.
  \item Étude de cas de base et visualisation 2D/3D d'exemples, dont
  \(f(x)=(x^2,x+1)\) et \(g(x)=\sin(x)/x\).
  \item Rédaction d'un rapport de 8 pages sous la supervision du professeur
  Luc Robbiano.
\end{compactitems}
\subsection*{Outils et logiciels}
LaTeX, GeoGebra, calcul différentiel, théorie de la mesure.
\subsection*{Résultats}
Démonstration rigoureuse et illustrations d'exemples où des ensembles de
valeurs critiques de mesure nulle peuvent comporter une infinité de points.
\projectfigure{../Project_4/Project_7/Pictures/fig_1_3d_curve_zero_measure_plane.png}
{Exemple géométrique illustrant une image de mesure nulle dans \(\mathbb{R}^3\).}
\endgroup

\clearpage
\begingroup
\small
\projecthead{Projet 13 / 13}{Méthode hyperbolique des moments (HyQMOM)}
\projectmeta{Synthèse bibliographique académique \textbar\ Mathématiques appliquées}
{Janvier 2026}
\subsection*{Objectif}
Rendre accessibles les travaux de Fox et Laurent (2022) sur les fermetures de
moments d'ordre arbitraire pour les équations cinétiques unidimensionnelles.
\subsection*{Méthode}
\begin{compactitems}
  \item Présentation de HyQMOM et comparaison des fermetures d'ordre
  \(2n+1\) avec les approches limitées aux ordres inférieurs.
  \item Explication des changements de variables sur les moments centrés et
  normalisés, et de l'invariance par translation et changement d'échelle.
  \item Synthèse de la factorisation du polynôme caractéristique et de la
  démonstration d'hyperbolicité fondée sur les racines de polynômes orthogonaux.
  \item Documentation de l'algorithme de fermeture direct par Chebyshev inverse
  à partir des moments bruts.
\end{compactitems}
\subsection*{Outils et logiciels}
LaTeX, analyse mathématique, polynômes orthogonaux.
\subsection*{Résultats}
Production d'une synthèse structurée de la théorie HyQMOM et de son algorithme
direct de fermeture pour des modèles cinétiques d'ordre arbitraire.
\projectfigure{../Project_4/Project_8/Pictures/fig_1_hyqmom_closure_algorithm.png}
{Schéma de l'algorithme de fermeture directe des moments HyQMOM.}
\endgroup
