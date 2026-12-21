# Radiographies thoraciques → JSON structuré avec un modèle Vision-Language

> ⚠️ **Prototype expérimental — non destiné au diagnostic.**

PFA (ESPRIT · EITA INNOV) : un modèle pré-entraîné (**MedGemma**) transforme une radiographie thoracique frontale en un JSON d'observations structurées, évalué sur un échantillon de 92 images du dataset Open-i. Les résultats et l'analyse sont détaillés dans le rapport (`docs/`).

## Contenu

```
notebooks/
  AnalyseRadio_Finale.ipynb   étude complète et évaluation
  Interface_gradio.ipynb      interface de démonstration
resultats/                    échantillon (CSV), métriques par finding (CSV), sorties du modèle (JSONL)
docs/                         rapport
requirements.txt              bibliothèques et versions
```

## Exécution (Google Colab, GPU T4)

1. **Accès à MedGemma** : sur [huggingface.co](https://huggingface.co), accepter la licence de [`google/medgemma-1.5-4b-it`](https://huggingface.co/google/medgemma-1.5-4b-it) et de [`google/medgemma-4b-it`](https://huggingface.co/google/medgemma-4b-it), puis créer un token (*Settings → Access Tokens*, type *Read*).
2. **Dans Colab** : icône 🔑 *Secrets* → ajouter un secret `HF_TOKEN` avec ce token → activer « Accès au notebook ».
3. *Exécution → Modifier le type d'exécution → GPU T4*.
4. **Interface** : ouvrir `notebooks/Interface_gradio.ipynb` et exécuter les cellules dans l'ordre. Un lien `gradio.live` s'affiche ; téléverser une radiographie frontale ou choisir un exemple, puis cliquer sur **Analyser**.
5. **Évaluation** : ouvrir `notebooks/AnalyseRadio_Finale.ipynb`, exécuter la mise en place, téléverser `resultats/echantillon_eval.csv` dans `/content/pfa-cxr-vlm/`, puis exécuter les sections 6 et 7.

Installation locale (GPU NVIDIA ≥ 12 Go) : `pip install -r requirements.txt`

## Données et licences

- Dataset : Open-i (Indiana University), via [`ykumards/open-i`](https://huggingface.co/datasets/ykumards/open-i). Il est téléchargé à l'exécution et n'est ni versionné ni redistribué.
- Modèles : MedGemma (Google), licence *Health AI Developer Foundations*.
