---
title: "Κλάση Rule"
type: docs
weight: 90
url: /el/python-net/aspose.gis.rendering.symbolizers/rule/
---

**Summary:** A user-defined rule for [RuleBasedSymbolizer](/psd/python-net/aspose.gis.rendering.symbolizers/rulebasedsymbolizer/).

**Module:** [aspose.gis.rendering.symbolizers](/psd/python-net/aspose.gis.rendering.symbolizers/)

**Full Name:** aspose.gis.rendering.symbolizers.Rule

**Aspose.PSD Version:** 25.9.0

## **Properties**
| **Name** | **Type** | **Access** | **Description** |
| :- | :- | :- | :- |
| is_else_rule | bool | r | Επιστρέφει μια τιμή που υποδεικνύει αν αυτός ο κανόνας είναι "else-rule". |
| is_filter_rule | bool | r | Επιστρέφει μια τιμή που υποδεικνύει αν αυτός ο κανόνας είναι "filter-rule". |
| symbolizer | [VectorSymbolizer](/psd/python-net/aspose.gis.rendering.symbolizers/vectorsymbolizer) | r | Symbolizer για εφαρμογή στο χαρακτηριστικό. |
## **Methods**
| **Name** | **Description** |
| :- | :- |
| [create_else_rule(symbolizer)](#create_else_rule_symbolizer_1) | Δημιουργεί νέο κανόνα που εφαρμόζει ένα symbolizer στο χαρακτηριστικό όποτε δεν ταιριάζει με κανέναν κανόνα φίλτρου. |


### Method: create_else_rule(symbolizer)  [static] {#create_else_rule_symbolizer_1}


```
 create_else_rule(symbolizer) 
```

Δημιουργεί νέο κανόνα που εφαρμόζει ένα symbolizer στο χαρακτηριστικό όποτε δεν ταιριάζει με κανέναν κανόνα φίλτρου.

**Parameters:**

| Παράμετρος | Τύπος | Περιγραφή |
| :- | :- | :- |
| symbolizer | [VectorSymbolizer](/psd/python-net/aspose.gis.rendering.symbolizers/vectorsymbolizer) | Symbolizer για εφαρμογή. |

**Returns**

| Τύπος | Περιγραφή |
| :- | :- |
| [Rule](/psd/python-net/aspose.gis.rendering.symbolizers/rule) | Νέο αντικείμενο Rule. |


