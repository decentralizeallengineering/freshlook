# freshlook metrics: officeops

Generated 2026-12-22. Files: 52. Code lines: 8733. Test lines: 1911. Test-to-code ratio: 0.219.

## Lines of code by top-level directory
- xlsxops: 5386
- docxops: 2897
- pdfops: 2361

## Complexity growth (git history)
- Weeks with commits: 3. Net lines: 13018.
- Lines added per week: 13358.0 (first half) then 203.5 (second half).
- Commits per week: 8.0 (first half) then 6.5 (second half).
  - 2026-W44: +13358 -6 in 8 commits
  - 2026-W46: +133 -48 in 8 commits
  - 2026-W52: +274 -693 in 5 commits

## Possible duplicate mechanisms (40 clusters)
- __init__ (docxops/src/docxops/__init__.py), __init__ (pdfops/src/pdfops/__init__.py), __init__ (xlsxops/xlsxops/__init__.py)
- call (docxops/src/docxops/__init__.py:21), call (xlsxops/xlsxops/__init__.py:22), _call (xlsxops/xlsxops/formula.py:1864)
- _core (docxops/src/docxops/_core.py), _core (pdfops/src/pdfops/_core.py), _core (xlsxops/xlsxops/_core.py)
- _jsonable (docxops/src/docxops/_core.py:43), _jsonable (pdfops/src/pdfops/_core.py:49), jsonable (xlsxops/xlsxops/_core.py:51)
- operation (docxops/src/docxops/_core.py:48), operation (pdfops/src/pdfops/_core.py:77), operation (xlsxops/xlsxops/_core.py:90)
- deco (docxops/src/docxops/_core.py:56), deco (xlsxops/xlsxops/_core.py:101), deco (xlsxops/xlsxops/formula.py:1068)
- wrapper (docxops/src/docxops/_core.py:66), wrapper (pdfops/src/pdfops/_core.py:97), wrapper (xlsxops/xlsxops/_core.py:105)
- name_of (docxops/src/docxops/_xml.py:380), name (xlsxops/xlsxops/_core.py:601), _name (xlsxops/xlsxops/formula.py:1839)

## Python dead-file candidates (0)

## Largest functions
- pivot_summary in xlsxops/xlsxops/ops_data.py:596, 163 lines
- flatten_form in pdfops/src/pdfops/form_ops.py:325, 114 lines
- replace_name_overlay in pdfops/src/pdfops/compose_ops.py:81, 109 lines
- data_validation in xlsxops/xlsxops/ops_format.py:363, 109 lines
- from_csv in xlsxops/xlsxops/ops_data.py:924, 107 lines
- lookup in xlsxops/xlsxops/ops_data.py:475, 102 lines
- add_toc in docxops/src/docxops/toc.py:140, 98 lines
- set_heading_numbering in docxops/src/docxops/structure.py:183, 96 lines
- tokenize in xlsxops/xlsxops/formula.py:185, 92 lines
- chart in xlsxops/xlsxops/ops_format.py:125, 92 lines
