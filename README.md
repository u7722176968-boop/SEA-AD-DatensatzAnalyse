# SEA-AD-DatensatzAnalyse
Dieser Code ist Teil der Besonderen Lernleistung (BeLL) von Leopold Stehr.
Die BeLL beschäftigt sich mit dem Einfluss des Interleukin 12 Signalwegs auf die Alzheimer-Demenz. Hierfür wurde mit Scanpy (einer für snRNA-seq-Daten entwickelten Python-Bibliothek) eine Expressionsanalyse in Abhängigkeit der Braak- und Thal-Stadien unterschiedlicher Zelltypen des mittleren temporalen Gyrus durchgeführt. Aufbauend darauf wurde die Aktivität des Signalwegs durch den aus Tirosh et al., 2016 etablierten Score und einen selbst entwickelten Perzentilranking-Score ausgewertet und eine Geschlechtsdifferenzierung durchgeführt. Zur Überprüfung des Survivorship Bias bzw. einer Schutzreaktion bei fortschreitender Krankheit habe ich einen Zellkompositionstest durchgeführt.
Der analysierte SEA-AD-Datensatz ist unter https://sea-ad-single-cell-profiling.s3.amazonaws.com/index.html#MTG/RNAseq/ abrufbar.
Zur Ausführung des Codes ist Google Colab empfehlenswert, da dort ein Datensatz via google drive eingefügt werden kann.
Der Code wurde, aufgrund der Größe des SEA-AD-Datensatz, auf den Rechnern der Universitätsklinik Leipzig ausgeführt.
Die Analyse wurde in Google Colab 1.0.0 mit Python 3.12.13 unter Nutzung von scanpy 1.12.2, pandas 2.3.3, numpy 2.0.2, matplotlib 3.10.0, seaborn 0.13.2, marsilea 0.6.2, scipy 1.16.3, anndata 0.12.19 und statsmodels 0.14.6 vorgenommen.
Der Seed für den hintergrundkorrigierten Score entspricht random_state = 0 (default Einstellung).
