# Skills tierces

| Skill | Source | Commit | Licence |
|---|---|---|---|
| paper-lookup (v2.4) | https://github.com/K-Dense-AI/scientific-agent-skills/tree/main/skills/paper-lookup | 593377bb048752abb0152deab9fbb1083a6087df | MIT (voir LICENSE-K-Dense-scientific-agent-skills.md) |
| database-lookup (v1.8) | https://github.com/K-Dense-AI/scientific-agent-skills/tree/main/skills/database-lookup | 593377bb048752abb0152deab9fbb1083a6087df | MIT (voir LICENSE-K-Dense-scientific-agent-skills.md) |

Copiées sans modification. Revue avant import : scripts Python en bibliothèque standard uniquement,
appels HTTP vers les seules API documentées, aucune écriture hors sortie explicite (`-o`),
lecture du `.env` limitée aux clés nommées.

Règles d'usage :
- Ne jamais mettre de donnée nominative (patient, client, salarié) dans une requête : elles partent vers des API publiques externes.
- Clés API optionnelles (variables d'environnement, jamais commitées) : NCBI_API_KEY, S2_API_KEY, OPENALEX_API_KEY, CORE_API_KEY, FRED_API_KEY.
- Toute synthèse sur des plantes ou des actifs est validée par un pharmacien avant diffusion.
- Mise à jour : recopier les dossiers depuis la source et relire le diff avant commit.
