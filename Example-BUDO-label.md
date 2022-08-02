# Examples of BUDO key label structure

## General structure of BUDO key

①_②_③_④_⑤\$⑥_⑦_⑧_⑨_⑩_⑪\$⑫_⑬_⑭_⑮_⑯

---

① free category 1

② free category 2

③ free category 3

④ free category 4

⑤ free category 5

---

⑥ system

⑦ subsystem

⑧ subsubsystem

⑨ medium

⑩ signal type

⑪ function type

---

⑫ free category 6

⑬ free category 7

⑭ free category 8

⑮ free category 9

⑯ free category 10

---

## Example of high school

![Example of BUDO key label structure of a high school library room air temperature measurement](./images/examples-budo_label.png "Example of BUDO key label structure of a high school library room air temperature measurement")

①_②_③_④_⑤\$⑥_⑦_⑧_⑨_⑩_⑪\$⑫_⑬_⑭_⑮_⑯

BUDO key:

B+HIG.SCHO-1_Z+EAST_FL+1_R+LIBR_R.CD-5\$__SEN+MUL-1_AIR+IDA+MID_MEA+T_AV-1\$U+.C

---

In free categories, only the last selection (assignment or specification) occurs in the BUDO key. Therefore, in `①`, the BUDO translation of `building for education and research` (`EDU.RESE`) does not appear in the composite BUDO key. In free categories, assignments or specifications are separated by `+`. A special designation (e.g. number) gets a `-` as separator.

Within a BUDO vocabulary `.` is used as a separator, as can be seen in the example `HIG.SCHO`, to consistently name a school with the translation `SCHO`.

① B+HIG.SCHO-1

If a designation is not used, the separator `-` is not used either.

② Z+EAST

③ FL+1

④ R+LIBR

If an assignment or a specification is not used, the separator `+` is not used either.

⑤ R.CD-5

Each free category is separated from the other free categories with `_`. However, it only appears if it is actually used. From the standardized part (starting with the category `system`) the free part is separated with the dollar sign `$`.

---

Each standardized category is always used. The upper categories are always separated from each other with `_`. Each specification is separated with the help of `+`. Within a category the structure looks like this: `(assignment)+(specification 1)[+(specification 2)][+(specification 3)][-(designation)]`. The `system` categories ⑥ `system`, ⑦ `subsystem`, ⑧ `subsubsystem` contain only one specification and one designation. ⑨ `Medium/position` and ⑩ `signal type` contain up to three specifications and one designation. ⑪ `Function type` contains only one assignment and its designation. A separator is only used if the corresponding selection has been selected.

⑥ 

⑦ 

⑧ SEN+MUL-1

⑨ AIR+IDA+MID

⑩ MEA+T

⑪ AV-1

---

After the standardized categories, other free categories such as a unit can be added.

⑫ U+.C

⑬ 

⑭ 

⑮ 

⑯ 

---
