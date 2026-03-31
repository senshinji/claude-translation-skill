# Terminology Glossary JSON Schema

## Full Schema

```json
{
  "metadata": {
    "source_language": "string — e.g., 'Chinese', 'English'",
    "target_language": "string — e.g., 'English', 'Chinese'",
    "document_type": "string — e.g., 'conference agenda', 'contract', 'report'",
    "total_terms": "number",
    "high_confidence": "number",
    "medium_confidence": "number",
    "low_confidence": "number",
    "start_time": "string — ISO 8601 timestamp when researcher started",
    "end_time": "string — ISO 8601 timestamp when researcher finished",
    "web_search_failures": "number — count of terms where web search was unavailable"
  },
  "terms": [
    {
      "original": "string — the term as it appears in the source document",
      "category": "string — one of: organization, person, place, venue, title, technical, product, event",
      "context": "string — the sentence in the source where this term appears",
      "translation": "string — the verified translation",
      "confidence": "string — one of: high, medium, low",
      "sources": ["string — URLs of sources used to verify this translation"],
      "notes": "string — any relevant notes (why this translation was chosen, alternatives considered, etc.)"
    }
  ]
}
```

## Confidence Levels

| Level | Criteria | Action |
|-------|----------|--------|
| `high` | 2+ independent sources agree on the same translation | Use directly |
| `medium` | 1 reliable source found | Use but flag for reviewer |
| `low` | No authoritative source; best judgment used | Reviewer must validate |

## Categories

| Category | Examples | Search Strategy |
|----------|----------|-----------------|
| `organization` | ministries, s.r.o., sp. z o.o., foundations, associations | Search official website for name in target language |
| `person` | Speaker names, author names | Search published papers/profiles for English name |
| `place` | City names, country names | Standard geographic translation |
| `venue` | Conference rooms, hotel names | Check hotel/venue website; transliterate if proper noun |
| `title` | Job titles, honorifics | Search organization for official English titles |
| `technical` | Domain-specific terms | Search industry glossaries and standards |
| `product` | Brand names, product names | Search manufacturer website |
| `event` | Conference names, exhibition names | Search event official website |

## Example

```json
{
  "metadata": {
    "source_language": "Czech",
    "target_language": "Polish",
    "document_type": "conference agenda",
    "total_terms": 3,
    "high_confidence": 2,
    "medium_confidence": 1,
    "low_confidence": 0,
    "start_time": "2026-03-12T14:30:00Z",
    "end_time": "2026-03-12T14:35:22Z",
    "web_search_failures": 0
  },
  "terms": [
    {
      "original": "Ministerstvo zahraničních věcí České republiky",
      "category": "organization",
      "context": "Konferenci pořádá Ministerstvo zahraničních věcí České republiky",
      "translation": "Ministerstwo Spraw Zagranicznych Republiki Czeskiej",
      "confidence": "high",
      "sources": [
        "https://www.mzv.cz/pl",
        "https://pl.wikipedia.org/wiki/Ministerstwo_Spraw_Zagranicznych_Czech"
      ],
      "notes": "Official Polish name found on the ministry's Polish-language web page"
    },
    {
      "original": "Úřad vlády České republiky",
      "category": "organization",
      "context": "Ve spolupráci s Úřadem vlády České republiky",
      "translation": "Kancelaria Rządu Republiki Czeskiej",
      "confidence": "high",
      "sources": [
        "https://vlada.gov.cz/pl/"
      ],
      "notes": "Official Polish equivalent confirmed on the government office's Polish page"
    },
    {
      "original": "Sál Bedřicha Smetany",
      "category": "venue",
      "context": "Slavnostní zahájení proběhne v Sálu Bedřicha Smetany",
      "translation": "Sala Bedřicha Smetany",
      "confidence": "medium",
      "sources": [],
      "notes": "Named concert hall — proper noun preserved in source form, only adapted to Polish spelling conventions (no translation of the name itself)"
    }
  ]
}
```
