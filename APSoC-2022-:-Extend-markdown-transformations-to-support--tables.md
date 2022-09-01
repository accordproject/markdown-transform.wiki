### Project Overview

Currently, the markdown transformations do not support tables as a component even though the 'ui-markdown-editor' has a provision for creating new tables in the front-end. This leads to various errors and inconvenience for the users as they cannot copy/paste their tables or use the table in different formats. 

Therefore, this project aims to add table support to all the markdown transformations and further link them up with each other and with the front-end. This will ultimately help in getting rid of all the errors and provide a user-friendly interface that supports a brand new component in the Accord Project- "tables".

### Weekly progress and meeting notes

#### June 28, 2022:
- Selected contributor projects announced.
- Commencement of the community bonding period

#### June 28, 2022 - June 30, 2022:
- Selected contributor projects announced.
- Commencement of the community bonding period
- Started working on the [Commonmark models](https://github.com/accordproject/models/blob/master/src/markdown/commonmark%400.2.0.cto) as the first step for the transformations.

#### July 1, 2022 - July 13, 2022:
- Had first meeting with Dan on 1st July. We discussed the [project plan](https://docs.google.com/document/d/1n_SDKB5v-X3h8lHbyp7Bv-EzZJusGZkyY2T2yku6MJc/edit) for the summer, talked about what all needs to be done before the first evaluation and I asked for his feedback on the WIP Commonmark model.
- Incorporated the changes suggested by Dan for the model.
- Started working with the markdown-transform repository to understand how the transformations are being carried out before the coding begins.

#### July 14, 2022 - July 20, 2022:
- Coding officially began.
- Weekly meetings to be held with Dan and Diana every Tuesday at 2pm UK.
- Finalised the Commonmark model.
- Started writing up rules for the [Commonmark transformation](https://github.com/accordproject/markdown-transform/tree/master/packages/markdown-common).
- Started working on the [HTML transformations](https://github.com/accordproject/markdown-transform/tree/master/packages/markdown-html).
- **July 20, 2022**- got the [model](https://tanyachhabra641728.invisionapp.com/freehand/Accord-Project-AmBViTVxs?dsid_h=1a0a3f295bca28fd75e738cca1561c0ae36047c5c32807dbfa10af4d4f9642c9&uid_h=66f3c23336f461eaad2d369fc7eeb147ce651b19ad599d153ad9536e53d59a5b) approved by Dan and Diana. Presented the work done with the above transformations and got their feedback. We decided to complete the commonmark, the html and the slate DOM transformations before the first evaluations so that I can present the roundtrip and copy/paste functionality as a proof of work in the first demo.

#### July 20, 2022 - July 26, 2022:
- Completed the rules for the HTML transformations.
- Completed rules for the [Slate DOM transformations](https://github.com/accordproject/markdown-transform/tree/master/packages/markdown-slate).
- Created two PRs- one for the [models repo](https://github.com/accordproject/models/pull/159) and the other for the [markdown-transform repo](https://github.com/accordproject/markdown-transform/pull/507) (WIP).
- Tried to test the working of all the 3 conversions in the front-end but faced some errors and inconsistencies.
- **July 26, 2022,** - talked about the PRs and the difficulties faced during the weekly meetings. Discussed the approach to solve the problems with Dan and Diana. We decided to write up unit tests for all the transformations to eliminate any inconsistencies with the rules written and also to use the template-mark dingus for a visual representation. 

#### July 26, 2022 - August 3, 2022:
- Completed the tests for the 3 transformations.
- All the tests were passing, therefore concluded that the issue is with the UI editor and not the transformations.
- Edited the markdown-UI editor and doing that fixed some major errors related to the layout of the table.
- Realised there were some other errors as well related to the UI but decided to fix them later.
- Got the [models PR](https://github.com/accordproject/models/commit/d96ed86d516cc5f45aa07b5f5a00bcef83d9fcb4) merged.
- Prepared for the **first demo** - got the copy/paste and roundtrip working in UI-editor and prepared a presentation.
- **August 1, 2022,** - Discussed the UI progress with Dan and Diana. Talked about the failing build for the [markdown-transform PR](https://github.com/accordproject/markdown-transform/pull/507) and we realised that it was because of the conflicting namespaces of the different models.
- **August 3, 2022,- First Demo day**.

#### August 3, 2022 - August 9, 2022:
- Started working on template mark transformation and a new model for the same.
- Realised that template mark is just an extension of common mark like cicero mark and therefore we do not need to have a separate model for the same.
- **August 9, 2022,** - Discussed the final demo with the mentors and how we could present the remaining transformations. Decided that it will be done will the help of 'export' buttons in the UI editor which will be installed by Diana.

#### August 9, 2022 - August , 2022:
- 

### Major Milestones