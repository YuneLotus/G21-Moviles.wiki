# Sprint 3 - Deliverable

## Table of Contents

1. [Features](#1-features)
2. [Business Questions](#2-business-questions)
3. [Eventual Connectivity](#3-eventual-connectivity)
4. [Local Storage](#4-local-storage)
5. [Multi-threading](#5-multi-threading)
6. [Caching](#6-caching)
7. [Ethics Video](#7-ethics-video)
8. [Repository Evidence and Collaboration](#8-repository-evidence-and-collaboration)

### Team Responsibilities Overview

| Member | BQ | Platform | Strategy |
|---|---|---|---|
| Joel Niño | BQ 6 | Flutter | Local storage, eventual connectivity, caching and multi-threading of the login, main, friends, match and photo screens |
| Sofía Morato | BQ 8 | Flutter | Shared base (connection check and pending actions queue), local storage, eventual connectivity, caching and multi-threading of the schedule, Open Tables and recommendations screens |
| Miguel Cabrera | BQ 10 | Flutter | Local storage, eventual connectivity, caching and multi-threading of the register, interests, schedule setup, Google import and match found screens |
| Sofía Arias | BQ 2 | Kotlin | |
| Daniela Martínez | BQ 1 | Kotlin | |
| Nicolás Godoy | BQ 14 | Backend | |

**Repositories**

- Backend: [GapFinderBackend](https://github.com/GapFinder-Group21/GapFinderBackend)
- Frontend (Flutter / Dart): [GapFinderFrontEnd-Dart](https://github.com/GapFinder-Group21/GapFinderFrontEnd-Dart)
- Frontend (Kotlin): [front-kotlin](https://github.com/GapFinder-Group21/front-kotlin)
- Kanban boards: [Backend board](https://github.com/orgs/GapFinder-Group21/projects/2) · [Dart board](https://github.com/orgs/GapFinder-Group21/projects/4) · [Kotlin board](https://github.com/orgs/GapFinder-Group21/projects/5)

---

### Diagram Source Files

| Owner | Editable diagram file |
|---|---|
| Sofía Morato | [read-path](https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=s3-eventual-connectivity-read-path.drawio&dark=auto#R%3Cmxfile%3E%3Cdiagram%20name%3D%22read-path%22%20id%3D%22read-path%22%3E1Zpdd%2BI2EIZ%2FDWfTmx5jg4HLhEA%2Bt90N3Xb3qkfYY6wTI1FZDkl%2FfTWybIztPSHGCfUN4NGHpffRjEY69Jzp%2BvlKkE34mfsQ9WzLf%2B45lz3b7rujifpCy4uxWI6dWlaC%2Bsa2Myzov5BVNNaE%2BhDvVZScR5JujNHU8zhj4Mm9ikQIvt1vG%2FBo%2F60bsoKKYeGRqGr9i%2FoyNFYney8WXANdhebVI9cUrElW2RjikPh8WzA5s54zFZzL9Nf6eQoRqpfpkrab%2F6Q0H5gAJg9pIKlUk6o0Mv3E8iWbsoRnVXYRynWkDH31M%2BBMGjT9cfZsGmA5ieiKqd8RBNgy7fGJRInpcfakXpeQaMeJPlGplsS5soRKFMUKx%2BAJAKalQm5q6BI%2FfSKJ6RKEGlxh3GamV8DXIMUL9lZg4RjltztwE8vYTC8ZHLM8h2bhmEWzyvvd6ap%2BGGnrZT4%2FRGLBE%2BaDn8knPKOuGrFzsQ2phMWGeGjZKr8qwaBRNOURF7orxx%2FC2B8oeywFf4RCydheOq5bwmfX8fkjBD2%2BxMcx2xbfAItLUBroP6zqb7v7%2Bjv9fQCDFghcHENAC%2FRGAgTGgVdHwPXGsAwOJ%2FAnhW0WQyMay5SC5OpjWvCbBYgn6mGDMxr%2FHgQRZephio1ILL9tlMOA%2F0sjZG4VmTMoucxoH1k%2Fc7NjmE0PYhby9TKJ3wwoCALbqwXku0t3eJCL3GgSIQiUnTIJgoEa6LwU0v7eRAnW7OEq1P4jQMc9Af8kEMsMp9S8z7%2FcIMQBTrMZr35NjHsNWCth7rKDTvYAxEepQoIcKHKKyROOD%2Fehxdd7NaDUj67pE%2FJRr0ghqsFAa%2F5U3oImpRBoteBPs075U4wTDClb7YjMm7mD1WDLmbSg9%2Fyj3aGFXX%2BRZl5Uar2UXFlYWhIV0HDpf1pQlgY4eKa9qdO7cNgnVIr5eWVJ19pVgtyCm5D6SvQ%2B1AjjuIbicJ9if7ifuLXhNFcfDDEYe1DvR8vxcDC03gAxVX4NcYznmRyHDnRZBjfdccaY9gC4jTFJkPQykZIzHRx1Bq4XxZo8gg6SKg9pBnL09vDntpECXnci%2FGmRAwFxqHOKHOP9wzcNc83VrHWKcSbJEncgywdJaJSyDAQF7YgxqGUYtphAlBCNrHdIIG66HTERAON7iZ1OKBgADrilXMEukehbJW%2FJGx2D4raDudx5%2FJj7i8rEt1w8aj9RuxFPkMa4eVJdB6KURIzsd0ja7v7vUeuS%2BlnYIize6hwhjVuYBLxjzlaRu42c7b67EShd99nWkV6QmawM8%2BcM0tlrZ5pm%2FlGXng3Kgap06GwlQfvcQWLpzU52R6BzLAEyESxOj50pyvzqU0DEiY87yfJFY4whwlzujLMHtc1w0fRmpyYVexWaM2lhowfTJ%2FiVm%2FYqRp4IL4vwFbLYQ3btzNSZZJ%2BdyoXO8cJfPS4j7j2mpjmNsgopxOwW366Bp0458rt6sH4dmqcfeedq1oUifMQyK0eu8ugVmNlUV0E9HwWbSHTLogZHad1vpvVFd7Wenkxru5nW0%2B5qfVnR%2Bjf%2BUWo7zdS%2B7K7as5Ot7EEzrWcn1LqgdEHc70Xhd2VVrecVrX%2Fg1cfHyD3sntxHLu2rEwYSt3Nhu%2F%2FzxW0dsrivT7m4R83kvu6u3DenlHvcObmPjSW3J4wlk2Zq33ZX7buTJSX9hufIu%2B5GkvtTRpJ%2Bw7PkCfU%2BNgt8h%2FONbqrmR14KFTacMlkE%2BQUNu4sYd1C6PBuU%2Ftr3Sv2BY5VQpyPYgc%2BncuBaaHjW%2Ffzxa8EncZjf%2FrW1MKp7zPt4oXrc%2FSE0BbX7X60z%2Bw8%3D%3C%2Fdiagram%3E%3C%2Fmxfile%3E) [write-path](https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=s3-eventual-connectivity-write-path.drawio&dark=auto#R%3Cmxfile%3E%3Cdiagram%20name%3D%22write-path%22%20id%3D%22write-path%22%3E1Ztbd5s4EMc%2FjU%2BTlx7uxo%2BJe9me093N1m2TPO2RYTDaYMQKETv76Vc3wGDSOpjY5SGO0A34%2F2ZGIzmZ2PP19iNFWfw7CSGZWEa4ndjvJpZlurbDf4maJ1Xju7aqWFEc6k51xQL%2FB7rS0LUFDiFvdGSEJAxnzcqApCkErFGHKCWbZreIJM27ZmgFexWLACX7tbc4ZHH5XoZRN%2FwGeBXrW8%2FKhjUqO%2BuKPEYh2exU2e8n9pwSwlRpvZ1DIsQrdVHjPjzTWj0YhZQdMoBhxl9qb5CeJ2dP5Ssz2PK265itE15h8mJEUqbRmH55rQeIdpTgVcrLCURipJrxESWFnvH9I79dgZKaE37EjFvEFa%2BJuSicVSo%2BeAMRBZyLR0KPEMom8ZmLJ7aMiwzSEKerqrfo%2BW8BBVzq2wLlL7DzblqNj0DWwOiTuOMOL1vT2dRwK4R6lhKgtmBXG5c2rFU1b609L2j5u1FcHYKBkiINISwlpoEmwJ%2FYvt7EmMEiQ4Go2XDXawHDSTInCaFyKjt0wQ8dXp8zSh5gp8W3lrbntRBbXQy%2FxiCfrwgVCIayfI8bi5FoSwHCXF6CvGIbQh8EvH8I5t24PkYCnK4qoiCAjKkypyyR8x8KHGuu6ylkhLJ%2BiKf7iG2vhXjaZOwMAPn6IMgxWS%2BL%2FMVEoyiygqCLaOgtPfcgop80Iiog4ZQB5aQm9odeIpvGvsqW01TZtpsq8yh6vMzzY3xJCvNCX0LgR53Ke4EPy%2BgQ5RfKyrH0FRn%2BLhheAylEhS8e%2FbKKexQSgsLKmfKAAqRveelT1OFhEcJJrlxGzi4DKaOAmAqlubzjLu8%2BsP0Oj2qx9vwWa28A1jdjcSn%2BSbKM5Pz%2Bu%2BERJZxEKNQsVzHhbWVYNIQOOjL2i3Sm1QGmtZpV1xpMBfMYMF9O7YQDLGhzlAYyWVW86ryCpHphSgmLVZXKR3QGEsiBN6p%2FP1AdDlSlGd1ZR4XtGEyLEflPjtbi1wM8Pes4J%2FIQxx5A%2Bq8j9JB3ZMcJZK6u0CwLxlrxLEdPAt0b6RX8DUW3UHxA%2BogRfXMiL3GGyCi%2BHYKK7%2BYyUQyeEsyZUZsLuFT4Pi9LJksUPKwk1D8LxvuV%2B6Vcq%2F7yTB5MDnbahXXmTW10ENaFzLxVji2TD5zWq1bBlmQrLtFS7BaNi8Vfn%2FkDinykSDHPyGX%2FELYyUErKYZHB39JPezCedTCetf3RbUB2ZwNk59%2BP8cezbsHKHbRUnwIraKozPoUQZZl8C0SZcEl%2Bmx%2Ftrnsg834eQn2ztXqZA%2Fjl7alD6ACZfpQUeXxxqaKn2NzWC5w8m%2BJ8klDuco0I03K3KzMQQ44VmjHtrWKPcCpizhDE7n71fONWnVeEuN5giZgtPSbfAO2dZpgvV9w1Bwhr9x3Hgr98nmFtt2WgcozZbqah16dcrjMJsJ4Rq%2BMEqDr407O4VnORmQ5xBHRvjTBk%2FVEdJgClYrjAIQ8TckayxlKjQxhfa2SSLs8r5OkCYgzWWXUAUeQ9wXVlgC1wU68NboDAdW%2BPEJxjmAqOY9hlwdcFa1Z6mMudTSLVjASfiTisFKONizUSvuhelseujGJ5cpQgxsPhKzE0DeM1IDonhhj5AXSvSEvfFVuTAyBepUI%2FIo5lBbcS1vPhsPZGdTQ4KY8M88olN0imiK%2FErjosH5Id6Dkg3Pt6bh8mKWhQyrfHV8xQfleVisSqQZBnZFfiW0J%2BuUwIX%2Fll1QeclB0UyvKrP6sDIWwxu%2BMXxltXX91Xk%2FO33mkSl6LNqMDzJH0F%2Bm32baGbD6eLGH5synKU1mY%2Fra%2FPp7W5o%2FSOuHda3Fpp2bav9XxP63vITyW3NTq5jzXtm%2F0kg5xKbbuf2jdnVPt54zYPMe4v5zRuZ3xyH2ncizMat9tP7cV4jfvrOY3bG5%2FcRxr3tzMa97Sf2t9Or3aI8rjaQgyVo3wfOh%2BUQ%2Fmrqs267pARnLJdB7oRFZNnv8f3nNZfmf2kv93szwvqCWoTqF7lMKvw%2B1nF9%2FH64O3QhnCwB876aX07Xq3vzqa12XPHezdescvD6h21ycM5gtzMawW52U%2BCnPPD%2FscHObPnlnzMxmD9EuvdS03Bb6%2BPg5tCz%2BOCMZuCPUpTMKs%2FLno1W%2Bh5mDFmW3DGaQv2jwe81Bb4Zf2fIqp7%2Ff829vv%2FAQ%3D%3D%3C%2Fdiagram%3E%3C%2Fmxfile%3E)|
| Joel Niño | [read-path](https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=s3-eventual-connectivity-read-path.drawio&dark=auto#R%3Cmxfile%3E%3Cdiagram%20name%3D%22read-path%22%20id%3D%22read-path%22%3E1Zpdd%2BI2EIZ%2FDWfTmx5jg4HLhEA%2Bt90N3Xb3qkfYY6wTI1FZDkl%2FfTWybIztPSHGCfUN4NGHpffRjEY69Jzp%2BvlKkE34mfsQ9WzLf%2B45lz3b7rujifpCy4uxWI6dWlaC%2Bsa2Myzov5BVNNaE%2BhDvVZScR5JujNHU8zhj4Mm9ikQIvt1vG%2FBo%2F60bsoKKYeGRqGr9i%2FoyNFYney8WXANdhebVI9cUrElW2RjikPh8WzA5s54zFZzL9Nf6eQoRqpfpkrab%2F6Q0H5gAJg9pIKlUk6o0Mv3E8iWbsoRnVXYRynWkDH31M%2BBMGjT9cfZsGmA5ieiKqd8RBNgy7fGJRInpcfakXpeQaMeJPlGplsS5soRKFMUKx%2BAJAKalQm5q6BI%2FfSKJ6RKEGlxh3GamV8DXIMUL9lZg4RjltztwE8vYTC8ZHLM8h2bhmEWzyvvd6ap%2BGGnrZT4%2FRGLBE%2BaDn8knPKOuGrFzsQ2phMWGeGjZKr8qwaBRNOURF7orxx%2FC2B8oeywFf4RCydheOq5bwmfX8fkjBD2%2BxMcx2xbfAItLUBroP6zqb7v7%2Bjv9fQCDFghcHENAC%2FRGAgTGgVdHwPXGsAwOJ%2FAnhW0WQyMay5SC5OpjWvCbBYgn6mGDMxr%2FHgQRZephio1ILL9tlMOA%2F0sjZG4VmTMoucxoH1k%2Fc7NjmE0PYhby9TKJ3wwoCALbqwXku0t3eJCL3GgSIQiUnTIJgoEa6LwU0v7eRAnW7OEq1P4jQMc9Af8kEMsMp9S8z7%2FcIMQBTrMZr35NjHsNWCth7rKDTvYAxEepQoIcKHKKyROOD%2Fehxdd7NaDUj67pE%2FJRr0ghqsFAa%2F5U3oImpRBoteBPs075U4wTDClb7YjMm7mD1WDLmbSg9%2Fyj3aGFXX%2BRZl5Uar2UXFlYWhIV0HDpf1pQlgY4eKa9qdO7cNgnVIr5eWVJ19pVgtyCm5D6SvQ%2B1AjjuIbicJ9if7ifuLXhNFcfDDEYe1DvR8vxcDC03gAxVX4NcYznmRyHDnRZBjfdccaY9gC4jTFJkPQykZIzHRx1Bq4XxZo8gg6SKg9pBnL09vDntpECXnci%2FGmRAwFxqHOKHOP9wzcNc83VrHWKcSbJEncgywdJaJSyDAQF7YgxqGUYtphAlBCNrHdIIG66HTERAON7iZ1OKBgADrilXMEukehbJW%2FJGx2D4raDudx5%2FJj7i8rEt1w8aj9RuxFPkMa4eVJdB6KURIzsd0ja7v7vUeuS%2BlnYIize6hwhjVuYBLxjzlaRu42c7b67EShd99nWkV6QmawM8%2BcM0tlrZ5pm%2FlGXng3Kgap06GwlQfvcQWLpzU52R6BzLAEyESxOj50pyvzqU0DEiY87yfJFY4whwlzujLMHtc1w0fRmpyYVexWaM2lhowfTJ%2FiVm%2FYqRp4IL4vwFbLYQ3btzNSZZJ%2BdyoXO8cJfPS4j7j2mpjmNsgopxOwW366Bp0458rt6sH4dmqcfeedq1oUifMQyK0eu8ugVmNlUV0E9HwWbSHTLogZHad1vpvVFd7Wenkxru5nW0%2B5qfVnR%2Bjf%2BUWo7zdS%2B7K7as5Ot7EEzrWcn1LqgdEHc70Xhd2VVrecVrX%2Fg1cfHyD3sntxHLu2rEwYSt3Nhu%2F%2FzxW0dsrivT7m4R83kvu6u3DenlHvcObmPjSW3J4wlk2Zq33ZX7buTJSX9hufIu%2B5GkvtTRpJ%2Bw7PkCfU%2BNgt8h%2FONbqrmR14KFTacMlkE%2BQUNu4sYd1C6PBuU%2Ftr3Sv2BY5VQpyPYgc%2BncuBaaHjW%2Ffzxa8EncZjf%2FrW1MKp7zPt4oXrc%2FSE0BbX7X60z%2Bw8%3D%3C%2Fdiagram%3E%3C%2Fmxfile%3E) [write-path](https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=s3-eventual-connectivity-write-path.drawio&dark=auto#R%3Cmxfile%3E%3Cdiagram%20name%3D%22write-path%22%20id%3D%22write-path%22%3E1Ztbd5s4EMc%2FjU%2BTlx7uxo%2BJe9me093N1m2TPO2RYTDaYMQKETv76Vc3wGDSOpjY5SGO0A34%2F2ZGIzmZ2PP19iNFWfw7CSGZWEa4ndjvJpZlurbDf4maJ1Xju7aqWFEc6k51xQL%2FB7rS0LUFDiFvdGSEJAxnzcqApCkErFGHKCWbZreIJM27ZmgFexWLACX7tbc4ZHH5XoZRN%2FwGeBXrW8%2FKhjUqO%2BuKPEYh2exU2e8n9pwSwlRpvZ1DIsQrdVHjPjzTWj0YhZQdMoBhxl9qb5CeJ2dP5Ssz2PK265itE15h8mJEUqbRmH55rQeIdpTgVcrLCURipJrxESWFnvH9I79dgZKaE37EjFvEFa%2BJuSicVSo%2BeAMRBZyLR0KPEMom8ZmLJ7aMiwzSEKerqrfo%2BW8BBVzq2wLlL7DzblqNj0DWwOiTuOMOL1vT2dRwK4R6lhKgtmBXG5c2rFU1b609L2j5u1FcHYKBkiINISwlpoEmwJ%2FYvt7EmMEiQ4Go2XDXawHDSTInCaFyKjt0wQ8dXp8zSh5gp8W3lrbntRBbXQy%2FxiCfrwgVCIayfI8bi5FoSwHCXF6CvGIbQh8EvH8I5t24PkYCnK4qoiCAjKkypyyR8x8KHGuu6ylkhLJ%2BiKf7iG2vhXjaZOwMAPn6IMgxWS%2BL%2FMVEoyiygqCLaOgtPfcgop80Iiog4ZQB5aQm9odeIpvGvsqW01TZtpsq8yh6vMzzY3xJCvNCX0LgR53Ke4EPy%2BgQ5RfKyrH0FRn%2BLhheAylEhS8e%2FbKKexQSgsLKmfKAAqRveelT1OFhEcJJrlxGzi4DKaOAmAqlubzjLu8%2BsP0Oj2qx9vwWa28A1jdjcSn%2BSbKM5Pz%2Bu%2BERJZxEKNQsVzHhbWVYNIQOOjL2i3Sm1QGmtZpV1xpMBfMYMF9O7YQDLGhzlAYyWVW86ryCpHphSgmLVZXKR3QGEsiBN6p%2FP1AdDlSlGd1ZR4XtGEyLEflPjtbi1wM8Pes4J%2FIQxx5A%2Bq8j9JB3ZMcJZK6u0CwLxlrxLEdPAt0b6RX8DUW3UHxA%2BogRfXMiL3GGyCi%2BHYKK7%2BYyUQyeEsyZUZsLuFT4Pi9LJksUPKwk1D8LxvuV%2B6Vcq%2F7yTB5MDnbahXXmTW10ENaFzLxVji2TD5zWq1bBlmQrLtFS7BaNi8Vfn%2FkDinykSDHPyGX%2FELYyUErKYZHB39JPezCedTCetf3RbUB2ZwNk59%2BP8cezbsHKHbRUnwIraKozPoUQZZl8C0SZcEl%2Bmx%2Ftrnsg834eQn2ztXqZA%2Fjl7alD6ACZfpQUeXxxqaKn2NzWC5w8m%2BJ8klDuco0I03K3KzMQQ44VmjHtrWKPcCpizhDE7n71fONWnVeEuN5giZgtPSbfAO2dZpgvV9w1Bwhr9x3Hgr98nmFtt2WgcozZbqah16dcrjMJsJ4Rq%2BMEqDr407O4VnORmQ5xBHRvjTBk%2FVEdJgClYrjAIQ8TckayxlKjQxhfa2SSLs8r5OkCYgzWWXUAUeQ9wXVlgC1wU68NboDAdW%2BPEJxjmAqOY9hlwdcFa1Z6mMudTSLVjASfiTisFKONizUSvuhelseujGJ5cpQgxsPhKzE0DeM1IDonhhj5AXSvSEvfFVuTAyBepUI%2FIo5lBbcS1vPhsPZGdTQ4KY8M88olN0imiK%2FErjosH5Id6Dkg3Pt6bh8mKWhQyrfHV8xQfleVisSqQZBnZFfiW0J%2BuUwIX%2Fll1QeclB0UyvKrP6sDIWwxu%2BMXxltXX91Xk%2FO33mkSl6LNqMDzJH0F%2Bm32baGbD6eLGH5synKU1mY%2Fra%2FPp7W5o%2FSOuHda3Fpp2bav9XxP63vITyW3NTq5jzXtm%2F0kg5xKbbuf2jdnVPt54zYPMe4v5zRuZ3xyH2ncizMat9tP7cV4jfvrOY3bG5%2FcRxr3tzMa97Sf2t9Or3aI8rjaQgyVo3wfOh%2BUQ%2Fmrqs267pARnLJdB7oRFZNnv8f3nNZfmf2kv93szwvqCWoTqF7lMKvw%2B1nF9%2FH64O3QhnCwB876aX07Xq3vzqa12XPHezdescvD6h21ycM5gtzMawW52U%2BCnPPD%2FscHObPnlnzMxmD9EuvdS03Bb6%2BPg5tCz%2BOCMZuCPUpTMKs%2FLno1W%2Bh5mDFmW3DGaQv2jwe81Bb4Zf2fIqp7%2Ff829vv%2FAQ%3D%3D%3C%2Fdiagram%3E%3C%2Fmxfile%3E)|
| Miguel Cabrera | |
| Sofía Arias | |
| Daniela Martínez | |
| Nicolás Godoy | |

---

## 1. Features

### 1.1 All implemented functionalities

| # | Functionality | Description | Flutter app | Backend | Kotlin app |
|---|---|---|---|---|---|
| 1 | Register, login, and session | Students create an account with their email and password, log in, and stay logged in while their refresh token is valid. Logging out removes the session from the phone. | Miguel Cabrera, Joel Niño (welcome, login, API client), Sofía Morato (secure token storage) | Miguel Cabrera, Joel Niño, Sofía Arias, Sofía Morato, Daniela Martínez | Sofía Arias |
| 2 | Onboarding: interests and location permission | After registering, students choose their interests and give location permission so the app can work with their place on campus. | Miguel Cabrera, Sofía Morato (location permission screen); Sprint 3: Miguel Cabrera (the catalog of interests is saved in SQLite and kept in an LRU cache with an expiry policy; the chosen interests go to the pending actions queue without a connection; the register form is kept as a draft) | Daniela Martínez, Miguel Cabrera | Sofía Arias |
| 3 | Class schedule (manual) | Students add their class blocks by day and time and see their weekly schedule with their classes and free gaps. | Miguel Cabrera, Sofía Morato (schedule view); Sprint 3: Sofía Morato (the schedule is saved in SQLite and shown without a connection; the list of the day is built in an isolate) | Sofía Morato | Sofía Arias |
| 4 | Schedule import from Google Calendar | Students connect their Google account and import their classes from Google Calendar instead of typing them. | Miguel Cabrera, Joel Niño (Google connect screen), Sofía Morato (Google service); Sprint 3: Miguel Cabrera (the Google import says it needs a connection and the result of the last import is saved in a file) | Joel Niño, Sofía Morato, Sofía Arias, Daniela Martínez | Sofía Arias |
| 5 | Weekly gap generation | Every Sunday night, the backend creates next week's free gaps from each student's class schedule. Students can also generate them on demand. | Miguel Cabrera | Miguel Cabrera | Daniela Martínez |
| 6 | Matching between free gaps | From a free gap, students search for another student who is free at the same time. They can search by career or by shared interests, see the match found, and send a request. | Miguel Cabrera; Sprint 3: Miguel Cabrera (connecting with the candidate goes to the pending actions queue without a connection; the candidate seen is saved in SQLite) | Joel Niño, Daniela Martínez | Daniela Martínez |
| 7 | Match invitations and responses | Students receive match invitations, accept or reject them, and see the "It's a match" confirmation. Matches that already ended are marked as completed automatically. | Joel Niño (invitation, it's a match), Miguel Cabrera; Sprint 3: Joel Niño (invitations, matches and It's a match are saved in SQLite; accepting or declining without a connection goes to the pending actions queue) | Daniela Martínez, Joel Niño, Miguel Cabrera | Daniela Martínez |
| 8 | Friends | Students search other students by name, send friend requests, accept or reject them, and see their friends list. | Joel Niño; Sprint 3: Joel Niño (friends and requests are saved in SQLite; requests go to the queue without a connection; the search has an LRU cache) | Joel Niño | Daniela Martínez |
| 9 | Notifications | The backend creates a notification when someone proposes, accepts, or rejects a match. The main screen checks for new notifications regularly and opens the match invitation when one arrives. | Joel Niño (main screen, notification service); Sprint 3: Joel Niño (notifications are saved in SQLite; the check every 10 seconds is paused without a connection) | Miguel Cabrera | Daniela Martínez |
| 10 | GPS location and building detection | The app reads the phone's GPS and the backend finds the campus building the student is in. | Miguel Cabrera, Joel Niño (location log service), Sofía Morato (location banner); Sprint 3: Sofía Morato (the last building is saved in SharedPreferences and shown without a connection) | Sofía Morato, Joel Niño, Sofía Arias | Sofía Arias |
| 11 | Campus map | Students see the campus buildings and their current location on a map. | Sofía Morato | Sofía Morato, Miguel Cabrera | Sofía Arias |
| 12 | Nearby friends alert | When the student enters a different building, the app shows which friends are in that building and vibrates. | Miguel Cabrera, Joel Niño, Sofía Morato | Joel Niño, Sofía Morato | Sofía Arias |
| 13 | Open Tables | Students create an Open Table in four steps (activity, description, participants, location), see their own tables, open a table's details, and join other tables. Tables that already ended are closed automatically. | Sofía Morato (create, my tables, map), Miguel Cabrera, Joel Niño (Open Table models); Sprint 3: Sofía Morato (lists, detail and catalogs saved locally; join and leave go to the queue; LRU cache of the detail with an expiry policy; cached avatars), Joel Niño (the wizard preselects the favorite activity, BQ 6) | Sofía Arias, Miguel Cabrera | Sofía Arias |
| 14 | Open Table abandonment tracking | When a student leaves the creation wizard without publishing, the app reports the step where they left. | Sofía Morato, Miguel Cabrera, Joel Niño; Sprint 3: Sofía Morato (the report goes through the queue when there is no connection) | Miguel Cabrera, Joel Niño, Daniela Martínez, Sofía Arias | Sofía Arias |
| 15 | Favorite building and recommended Open Tables | The app finds the building where the student spends the most free time and recommends Open Tables there that fit their upcoming gaps. | Sofía Morato (recommendations screen), Miguel Cabrera, Joel Niño (Open Table models); Sprint 3: Sofía Morato (the last answer is saved in Hive and shown at once, then updated by the network) | Joel Niño, Sofía Morato, Sofía Arias | Daniela Martínez, Sofía Arias |
| 16 | Analytics endpoints and web dashboard | The backend answers each BQ through its own endpoint, and a web dashboard shows all the answers as charts grouped by type, with period and Top N filters. | – | Miguel Cabrera, Joel Niño, Sofía Morato, Sofía Arias, Daniela Martínez | –  |
| 17 | Mandatory photo when creating an Open Table | When a student creates an Open Table, the wizard asks for a photo taken with the camera or picked from the gallery. The photo is sent with the table and shown in the table detail. | Joel Niño (takePhoto and the camera permission in the Open Table wizard, OpenTablePhoto); Sprint 3: Joel Niño (the photo is compressed in an isolate, kept in pending_photos until the table is published and shown with an image cache) | Joel Niño | Sofía Arias |
| 18 | Use of the app without a connection | Students can open the app, see what they saw before and keep using the screens that do not need the network. What they do without a connection is saved and sent by itself when the connection returns. | Sofía Morato, Joel Niño, Miguel Cabrera | – | Sofía Arias, Daniela Martínez |
| 19 | Favorite activity in Open Table creation | The Open Table wizard opens with the activity that the student chooses most often already selected. | Joel Niño | Joel Niño | – |
| 20 | Gap reminders at the usual time | The reminder of each gap is sent at the time the student usually opens the app after a gap starts. | Sofía Morato | Sofía Morato | – |
| 21 | Dark and light mode with the light sensor | The app changes to dark mode when the ambient light is low and back to light mode when it is bright. | Sofía Morato | – | – |

---

## 2. Business Questions

| Sprint 1 # | Business Question (implemented version) | Type | Implemented by | Endpoint | Rationale | Answer format |
|---|---|---|---|---|---|---|
| 1 | | | Daniela Martínez | | | |
| 2 | | | Sofía Arias | | | |
| 6 | Which activity does the student choose most often when creating Open Tables, so the app can preselect it the next time they create one? | Type 2 | Joel Niño | GET /analytics/preferred-activity?since={dateTime} and GET /analytics/preferred-activity/user/{userId}?since={dateTime} | A student in a gap has little time, and every step to create an Open Table is a chance to give up. If the wizard already has their favorite activity selected, they create the table with fewer taps, and the answer improves a screen the student already uses (with a small "Tu favorita" label), so it is Type 2. It also tells the team which activity students really prefer. | Dashboard: the most preferred activity, the share of students who always repeat the same one and bars with the top activities. In the app: the preselected activity. |
| 8 | Which activities are never or rarely chosen when creating Open Tables? | Type 3 | Sofía Morato | GET /analytics/activities/unused?since={dateTime}&limit={n} | Every activity we offer makes the wizard longer, and an activity nobody chooses is a wrong option for the students. This question tells us which activities to keep, change or remove, so the team decides with data and not with guesses. It is a decision for the team and not a change in the app, so it is Type 3. An activity is NEVER if no table used it, RARELY if it is in less than 5 % of the tables (less than 1 of every 20) and OK otherwise. | Dashboard: how many activities are never chosen and which ones, and bars from the least to the most chosen. |
| 10 | What share of the match requests is rejected in each score range, and in which range are they rejected the most? | Type 3 | Miguel Cabrera | GET /analytics/matches/rejection-by-score?since={dateTime} | The score decides which student we suggest. If many matches of one score range are rejected, that score is not a good sign of a good match, and the team should change how the score is calculated or the minimum score we accept. It is a decision for the team and not a change in the app, so it is Type 3. Only the matches that were already answered (accepted or rejected) count. | Dashboard: a card with the five score ranges (0-50, 50-100, 100-150, 150-200 and 200+), the total, the rejected ones, the rejection percentage and the range with the highest rejection marked. |
| 14 | | | Nicolás Godoy | | | |

**Evidence**

**BQ 6: Joel Niño**

<table><tr><td align="center" valign="top"><a href="images/s3-joel-BQ6.png"><img src="images/s3-joel-BQ6.png" width="300"></a><br><sub><b>Image 1</b>: Dashboard, BQ 6 (Type 2): the most preferred activity and the ranking</sub></td></tr></table>

**BQ 8: Sofía Morato**

<table><tr><td align="center" valign="top"><a href="images/s3-sofia-BQ8.png"><img src="images/s3-sofia-BQ8.png" width="300"></a><br><sub><b>Image 2</b>: Dashboard, BQ 8 (Type 3): activities never or rarely chosen, with the 5 % rule</sub></td></tr></table>

**BQ 10: Miguel Cabrera**

<table><tr><td align="center" valign="top"><a href="images/s3-miguel-BQ10.png"><img src="images/s3-miguel-BQ10.png" width="300"></a><br><sub><b>Image 3</b>: Dashboard, BQ 10 (Type 3): rejection by score range, with the highest one marked</sub></td></tr></table>

### 2.1 Changes after feedback

| Sprint 1 # | Sprint 1 wording | Sprint 3 wording | What changed and why |
|---|---|---|---|
| 1 | | | Daniela Martínez |
| 2 | | | Sofía Arias |
| 6 | Which parts of the app do students spend the most time in during a gap? | Which activity does the student choose most often when creating Open Tables, so the app can preselect it the next time they create one? | We do not measure the time spent on each screen, but every Open Table already saves its activity. So we chose a question that our data can answer and that the app can use right away. |
| 8 | Which Gap features do students stop using after their first week? | Which activities are never or rarely chosen when creating Open Tables? | We do not measure the use of each feature by week, but we do save the activity of each Open Table. The new question shows which activities nobody uses, so we can keep, change or remove them. |
| 10 | | Which share of the match requests is rejected in each score range, and in which range are they rejected the most? | |
| 14 | | | Nicolás Godoy |

---

## 3. Eventual Connectivity

### 3.1 Flutter

#### 3.1.1 Strategies by person

The names come from the Eventual Connectivity class: network falling back to cache, cache then network, cache falling back to network, network only, cached on network response and generic fallback. The ones marked **(ours)** are not in the class, and we added them because the class talks about reading data and we also had to keep what the student does without a connection. Section 3.1.2 says what each one does and 3.1.3 says why we used it.

| Strategy | Sofía Morato | Joel Niño | Miguel Cabrera |
|---|---|---|---|
| **Network falling back to cache** | Schedule, Open Tables, my Open Tables, table detail | Friends, match, invitation, "It's a match" | — |
| **Cache then network** | Recommendations | — | — |
| **Cache falling back to network** | Catalogs of activities and buildings | — | Catalog of interests |
| **Network only** | — | Login, connect Google | Create account, Google Calendar import |
| **Cached on network response** | Every list she loads is saved when the network answers well | Every list he loads is saved when the network answers well | The catalog of interests is saved when the network answers well |
| **Generic fallback** | Initials in the avatar, our own message when nothing is saved | Camera icon in the photo, our own message when nothing is saved | Initial in the avatar of the candidate, our own message when there is no catalog and no connection |
| **Pending actions queue** (ours) | Join or leave a table, abandonment report, app opening | Friend requests, match invitations | Save the interests, connect with the candidate |
| **Paused check** (ours) | — | Notifications (every 10 s) and waiting (every 3 s) | — |
| **Cancel and retry** (ours) | — | Match search | — |
| **Local file** (ours) | — | Photo of the table | — |
| **Works locally** (ours) | Welcome, location permission | — | Schedule setup, candidate of the match |

#### 3.1.2 What each strategy is

| Strategy | Order | What it does |
|---|---|---|
| **Network falling back to cache** | network, then the saved copy | Asks the network first. If it fails or there is no connection, it shows the last saved copy with the time of the last update. |
| **Cache then network** | saved copy, then network | Shows the saved copy right away and, when the network answers, updates the screen and the saved copy. |
| **Cache falling back to network** | saved copy, then network | Uses what is saved and asks the network only if there is nothing or it is too old (for us, more than 24 hours). |
| **Network only** | network | The screen needs the network and we keep no copy. Without it we explain why and offer Reintentar. |
| **Cached on network response** | network, then save | Every good answer from the network is also saved on the phone, so the other strategies have something to show. |
| **Generic fallback** | nothing available | When there is no data and no network, we show a placeholder (initials, camera icon) or our own message, never the text of an error. |
| **Pending actions queue** (ours) | action, SQLite, network when it is back | What the student did without a connection is saved in SQLite and sent when the connection returns. One action per key, oldest first. |
| **Paused check** (ours) | check, stop, start again | A check that repeats (the book calls it verification based fetching) stops without a connection and starts again when it returns. |
| **Cancel and retry** (ours) | search, cut, Reintentar | A search that was running is cut with a clear message when the signal is lost, and the student can try again. |
| **Local file** (ours) | file in a folder of the app | The photo is copied to a folder of the app so it is not lost if the app closes or there is no connection. |
| **Works locally** (ours) | no network needed | The screen does not need data from the network, so it works the same. |

We also followed the class anti-patterns: the app is never blocked or stuck loading (every load has a time limit), the messages say what happens, and an action that waits in the queue says "Pendiente de enviar", so the student knows it will be sent later.

#### 3.1.3 Why we chose each strategy

| Who | Strategy | Where | Why |
|---|---|---|---|
| Sofía | **Network falling back to cache** | Schedule, Open Tables, my Open Tables, table detail | We want fresh data when the network answers, but with a bad signal the student needs the last thing they saw. |
| Sofía | **Cache then network** | Recommendations | The answer is slow, so showing the last one right away avoids waiting. |
| Sofía | **Cache falling back to network** | Catalogs of activities and buildings | They almost never change, so we ask the network only after 24 hours. |
| Sofía | **Pending actions queue** | Join or leave, abandonment report, app opening | What the student did is not lost and is sent when the signal returns. It is in SQLite, so it survives if the app closes. |
| Sofía | **Works locally** | Welcome, location permission | They need nothing from the network. |
| Joel | **Network only** | Login, connect Google | They need our back and Google, and there is nothing useful to save. We explain it and offer Reintentar. |
| Joel | **Network falling back to cache** | Friends, match, invitation, "It's a match" | They are lists per user that still help when they are a bit old. |
| Joel | **Pending actions queue** | Friend requests, match invitations | There is only one decision per request (accept and reject share a key), so many taps send one action. |
| Joel | **Paused check** | Notifications (10 s) and waiting (3 s) | Without a connection the repeated check would only fail and waste battery. |
| Joel | **Cancel and retry** | Match search | If the signal is lost, the search is cut with a clear message and a Reintentar button. |
| Joel | **Local file** | Photo of the table | The camera leaves the photo in a temporary folder that the phone can clean, so we copy it to a folder of the app. |
| Miguel | **Network only** | Create account, Google Calendar import | They need our back and Google, so there is nothing useful to show. We explain it, keep what the student typed and offer Reintentar. |
| Miguel | **Cache falling back to network** | Catalog of interests | The catalog almost never changes, so we use the saved one and ask the network only when nothing is saved. |
| Miguel | **Pending actions queue** | Save the interests, connect with the candidate | What the student chose is not lost and is sent when the signal returns. The last selection replaces the pending one (one key for each student), and one key for each pair of gaps keeps a single request. |
| Miguel | **Works locally** | Schedule setup, candidate of the match | The schedule setup can be left for later, and the candidate is already on the phone when the screen opens. |

#### 3.1.4 Scenarios and design

**Scenarios we manage**

| Scenario | What the app does | Evidence |
|---|---|---|
|    The student opens the app without a connection | The app opens with what is saved. If the session is saved, the student goes straight in. Each screen shows its own notice. | Image 4, Image 17 |
|    The connection is lost while a screen is open | The screen keeps what it has, shows a banner with the time of the last update and turns off only what needs the network. | Image 6, Image 7, Image 13, Image 19, Image 25, Image 26 |
|    The student does something without a connection (join, leave, accept, send a request, report) | The action is saved in a queue and the button says "Pendiente de enviar". | Image 14, Image 15, Image 20, Image 21, Image 27, Image 28 |
|    The student taps the same action many times | Only one action stays in the queue, so it is sent once. | Image 15, Image 20, Image 21, Image 28 |
|    The connection comes back | Each screen reloads by itself and the queue is sent in order. The student does not have to do anything. | Image 22, Image 29, Image 30 |
|    There is nothing saved and no connection | The screen shows its own message, with a retry button when it makes sense. We never show the text of an error. | Image 16 |
|    The student fills the registration without a connection | The form shows a banner, Create Account is off and what the student typed is kept, even if the app closes. | Image 36, Image 37 |
|    The student leaves the schedule setup for later or the Google import has no connection | The setup can be left with "Continuar más tarde". The import says it needs a connection and offers Reintentar when it returns. | Image 41, Image 42, Image 46, Image 47 |

**Strategy**

**Diagram file:** s3-eventual-connectivity-read-path.drawio · **Page:** 1. How a screen shows its data · **PNG filename:** s3-eventual-connectivity-read-path.png

![How a screen shows its data](images/s3-eventual-connectivity-read-path.png)

**Diagram file:** s3-eventual-connectivity-write-path.drawio · **Page:** 2. How an action is saved and sent · **PNG filename:** s3-eventual-connectivity-write-path.png

![How an action is saved and sent](images/s3-eventual-connectivity-write-path.png)

**Rationale:** We decided what happens in each screen instead of showing one message for the whole app. To show data we use network falling back to cache, cache then network and cache falling back to network, and we save every good answer from the network. To keep what the student does without a connection we use a queue saved in SQLite, so nothing is lost if the app closes. We chose this because on campus the signal comes and goes and our data is small. We did not use network only for everything because the app would be empty or frozen every time the signal drops, and we did not keep the actions in memory because they would be lost if the app closed.

The shared base, built by Sofía, is a service that checks the connection for real (wifi alone is not enough, so it also sends a small request to our API, with a limit of 4 seconds), a banner for each screen and the queue. The queue keeps one action per unique key (so nine taps send one action), sends the oldest first, counts "already done" (409) as sent and deletes what the back refuses for good. Every load also has a time limit, between 8 and 20 seconds depending on the screen (8 on the schedule and the tables, 15 on login and Google, 20 on friends and match), so nothing loads forever.

#### 3.1.5 Sofía Morato: 8 screens

| Scenario | Screen | Strategy | What happens without a connection | Evidence |
|---|---|---|---|---|
| Open the app | welcome | **Works locally** | It works the same. With a saved session the student goes in. Without one, a banner says "Sin conexión: podrás crear tu cuenta o entrar cuando vuelva internet". | Image 4 |
| Give location permission | location permission | **Works locally** | The permission is a phone setting, so it works. A banner says "Tu edificio se calculará cuando vuelva la conexión". | Image 5 |
| See my schedule | schedule | **Network falling back to cache** | Classes and gaps come from SQLite with "Sin conexión · mostrando tu último horario" and the time of the last update. The reminders keep working. | Image 6 |
| See the Open Tables | Open Tables | **Network falling back to cache** | The saved list is shown and the Join button is off ("Necesitas conexión para unirte"). The location banner shows "Último edificio: ML · hace N min" and sends no location. | Image 7, Image 8 |
| See my Open Tables | my Open Tables | **Network falling back to cache** | My saved tables, with "Sin conexión · mostrando tus mesas guardadas". | Image 9 |
| Create an Open Table | create Open Table | **Cache falling back to network** (catalogs) | Activities and buildings come from saved files, and the network is asked only if the files are older than 24 hours. The student can fill the whole wizard. Publish is off with "Publicar necesita conexión; no perderás lo que llenaste". | Image 10 |
| Leave the wizard | create Open Table | **Pending actions queue** | The abandonment report is queued once. The app opening is also queued, without a key, because every opening is a different event. | Image 11, Image 12 |
| See one table | table detail | **Network falling back to cache** | The detail comes from memory, then SQLite, then the network. Banner "Sin conexión · mostrando el último detalle guardado". If the table was never saved: "Sin conexión y aún no tenemos esta mesa guardada". | Image 13 |
| Join or leave a table | table detail | **Pending actions queue** | The action is queued, the button says "Pendiente de enviar" and the student can cancel it ("Cancelar solicitud"). When it is sent, the screen reloads and warns if the back refused it. | Image 14, Image 15 |
| See recommendations | recommendations | **Cache then network** | The last answer is shown right away from Hive and updated if there is a connection. With nothing saved: "Sin conexión y aún no tenemos recomendaciones guardadas". | Image 16 |

**Evidence**

**Open the app: welcome**

<table><tr><td align="center" valign="top"><a href="images/s3-sofia-SE1.jpeg"><img src="images/s3-sofia-SE1.jpeg" width="300"></a><br><sub><b>Image 4</b>: Welcome without connection</sub></td></tr></table>

**Give location permission: location permission**

<table><tr><td align="center" valign="top"><a href="images/s3-sofia-SE2.jpeg"><img src="images/s3-sofia-SE2.jpeg" width="300"></a><br><sub><b>Image 5</b>: Location permission without connection</sub></td></tr></table>

**See my schedule: schedule**

<table><tr><td align="center" valign="top"><a href="images/s3-sofia-SE3.jpeg"><img src="images/s3-sofia-SE3.jpeg" width="300"></a><br><sub><b>Image 6</b>: Schedule without connection: banner with the saved schedule (there were no classes that day)</sub></td></tr></table>

**See the Open Tables: Open Tables**

<table><tr><td align="center" valign="top"><a href="images/s3-sofia-SE4a.jpeg"><img src="images/s3-sofia-SE4a.jpeg" width="300"></a><br><sub><b>Image 7</b>: Open Tables without connection, Join disabled</sub></td><td align="center" valign="top"><a href="images/s3-sofia-SE4b-SC6.jpeg"><img src="images/s3-sofia-SE4b-SC6.jpeg" width="300"></a><br><sub><b>Image 8</b>: Open Tables without connection: last building and avatars shown from the cache</sub></td></tr></table>

**See my Open Tables: my Open Tables**

<table><tr><td align="center" valign="top"><a href="images/s3-sofia-SE5.jpeg"><img src="images/s3-sofia-SE5.jpeg" width="300"></a><br><sub><b>Image 9</b>: My Open Tables without connection</sub></td></tr></table>

**Create an Open Table: create Open Table**

<table><tr><td align="center" valign="top"><a href="images/s3-sofia-SE6.jpeg"><img src="images/s3-sofia-SE6.jpeg" width="300"></a><br><sub><b>Image 10</b>: Creating a table without connection, Publish disabled</sub></td></tr></table>

**Leave the wizard: create Open Table**

<p><a href="images/s3-sofia-SE10.png"><img src="images/s3-sofia-SE10.png" width="850"></a><br><sub><b>Image 11</b>: Abandonment in the outbox: in airplane mode I completed 2 steps and went back, and it stays in the queue</sub></p>

<p><a href="images/s3-sofia-SE11.png"><img src="images/s3-sofia-SE11.png" width="850"></a><br><sub><b>Image 12</b>: app_session in the outbox: when there is internet again these rows disappear and the action is done</sub></p>

**See one table: table detail**

<table><tr><td align="center" valign="top"><a href="images/s3-sofia-SE7.jpeg"><img src="images/s3-sofia-SE7.jpeg" width="300"></a><br><sub><b>Image 13</b>: Table detail without connection</sub></td></tr></table>

**Join or leave a table: table detail**

<table><tr><td align="center" valign="top"><a href="images/s3-sofia-SE9a.jpeg"><img src="images/s3-sofia-SE9a.jpeg" width="300"></a><br><sub><b>Image 14</b>: Joining a table without connection: Pendiente de enviar</sub></td></tr></table>

<p><a href="images/s3-sofia-SE9b.png"><img src="images/s3-sofia-SE9b.png" width="850"></a><br><sub><b>Image 15</b>: Outbox with one single row open_table_join after tapping Join</sub></p>

**See recommendations: recommendations**

<table><tr><td align="center" valign="top"><a href="images/s3-sofia-SE13.jpeg"><img src="images/s3-sofia-SE13.jpeg" width="300"></a><br><sub><b>Image 16</b>: Recommendations without connection: the favorite building comes from Hive</sub></td></tr></table>

**Rationale:** For the schedule and the tables we want fresh data when the network answers, but a student with a bad signal still needs the last data. The catalogs almost never change, so we ask the network only after 24 hours. What the student did (join, leave, report) goes to the queue so it is not lost.

#### 3.1.6 Joel Niño: 9 screens and the Open Table photo

| Scenario | Screen | Strategy | What happens without a connection | Evidence |
|---|---|---|---|---|
| Log in | login | **Network only** | Logging in needs the back. A banner says "Necesitas conexión para iniciar sesión" and the Reintentar button checks the connection. It stops after 15 seconds. | Image 17 |
| Use the main screen | main | **Paused check** | The tabs work and the app opens the last tab used. The check for notifications (every 10 seconds) is paused and starts again when the connection returns. The notifications come from SQLite. | Image 18 |
| See friends | friends | **Network falling back to cache** + **Pending actions queue** | Friends and requests come from SQLite ("Sin conexión · mostrando tus amigos guardados"). The search is off. Sending, accepting or rejecting a request goes to the queue and the button says "Pendiente de enviar". | Image 19, Image 20, Image 21, Image 22 |
| See my match | match | **Network falling back to cache** | The active gap and the match come from saved data. The button says "Buscar un match necesita conexión". | Image 18, Image 23 |
| Search for a match | searching match | **Cancel and retry** | If the connection is lost during the search, it stops with "Se perdió la conexión durante la búsqueda" and a Reintentar button. | Image 24, Image 25 |
| Wait for an answer | waiting | **Paused check** | The check (every 3 seconds) is paused. The banner says "Sin conexión · revisión en pausa" and the last saved state stays. | Image 26 |
| Receive an invitation | match invitation | **Network falling back to cache** + **Pending actions queue** | The saved invitation opens. Accepting or declining goes to the queue and the button says "Pendiente de enviar". | Image 27, Image 28, Image 29, Image 30 |
| See "It's a match" | it's a match | **Network falling back to cache** | The saved match is shown, read only, with "Actualizar necesita conexión". | Image 31, Image 32 |
| Connect Google | connect Google | **Network only** | The button is off with "Conectar Google necesita conexión", because the sign in happens on Google. | Image 33 |
| Take the table photo | create Open Table (photo only) | **Local file** | The photo is copied to a saved folder, so if the app closes or there is no connection, the wizard gets it back. Publish stays off without a connection, and the photo waits in that folder until the table can be published. | Image 34, Image 35 |

**Evidence**

**Log in: login**

<table><tr><td align="center" valign="top"><a href="images/s3-joel-E1.jpeg"><img src="images/s3-joel-E1.jpeg" width="300"></a><br><sub><b>Image 17</b>: Login in airplane mode: banner and Reintentar button</sub></td></tr></table>

**Use the main screen: main**

<table><tr><td align="center" valign="top"><a href="images/s3-joel-E3-E9.jpeg"><img src="images/s3-joel-E3-E9.jpeg" width="300"></a><br><sub><b>Image 18</b>: Main screen and Match screen in airplane mode: both banners and "Buscar un match necesita conexión"</sub></td></tr></table>

**See friends: friends**

<table><tr><td align="center" valign="top"><a href="images/s3-joel-E5.jpeg"><img src="images/s3-joel-E5.jpeg" width="300"></a><br><sub><b>Image 19</b>: Friends without connection: saved friends and search disabled</sub></td><td align="center" valign="top"><a href="images/s3-joel-E6.png"><img src="images/s3-joel-E6.png" width="300"></a><br><sub><b>Image 20</b>: Pendiente de enviar after tapping accept several times</sub></td></tr></table>

<p><a href="images/s3-joel-E7.jpeg"><img src="images/s3-joel-E7.jpeg" width="850"></a><br><sub><b>Image 21</b>: Outbox with one single row</sub></p>

<p><a href="images/s3-joel-E8.jpeg"><img src="images/s3-joel-E8.jpeg" width="850"></a><br><sub><b>Image 22</b>: Internet back: outbox empty and the list updated</sub></p>

**See my match: match**

<table><tr><td align="center" valign="top"><a href="images/s3-joel-E3-E9.jpeg"><img src="images/s3-joel-E3-E9.jpeg" width="300"></a><br><sub><b>Image 18</b>: Main screen and Match screen in airplane mode: both banners and "Buscar un match necesita conexión" (same image as in "Use the main screen")</sub></td></tr></table>

<table><tr><td align="center" valign="top"><a href="images/s3-joel-M1-match.jpeg"><img src="images/s3-joel-M1-match.jpeg" width="300"></a><br><sub><b>Image 23</b>: Match tab in airplane mode: saved gap, MATCH off and Buscar un match necesita conexión</sub></td></tr></table>

**Search for a match: searching match**

<table><tr><td align="center" valign="top"><a href="images/s3-joel-E10.jpeg"><img src="images/s3-joel-E10.jpeg" width="300"></a><br><sub><b>Image 24</b>: Search interrupted: Se perdió la conexión durante la búsqueda, with Reintentar</sub></td></tr></table>

<table><tr><td align="center" valign="top"><a href="images/s3-joel-M2b-retry.jpeg"><img src="images/s3-joel-M2b-retry.jpeg" width="300"></a><br><sub><b>Image 25</b>: Reintentar without a connection: the short notice Sigues sin conexión</sub></td></tr></table>

**Wait for an answer: waiting**

<table><tr><td align="center" valign="top"><a href="images/s3-joel-E11.jpeg"><img src="images/s3-joel-E11.jpeg" width="300"></a><br><sub><b>Image 26</b>: Waiting for a response without a connection: Sin conexión · revisión en pausa and the last saved state</sub></td></tr></table>

**Receive an invitation: match invitation**

<table><tr><td align="center" valign="top"><a href="images/s3-joel-E12.jpeg"><img src="images/s3-joel-E12.jpeg" width="300"></a><br><sub><b>Image 27</b>: Saved invitation: Accept pressed offline, Pendiente de enviar</sub></td></tr></table>

<p><a href="images/s3-joel-E13.jpeg"><img src="images/s3-joel-E13.jpeg" width="850"></a><br><sub><b>Image 28</b>: Outbox: one single match_invitation_accept row</sub></p>

<table><tr><td align="center" valign="top"><a href="images/s3-joel-E14a.jpeg"><img src="images/s3-joel-E14a.jpeg" width="300"></a><br><sub><b>Image 29</b>: Internet back: the invitation shows as already answered (accepted)</sub></td></tr></table>

<p><a href="images/s3-joel-E14b.jpeg"><img src="images/s3-joel-E14b.jpeg" width="850"></a><br><sub><b>Image 30</b>: Internet back: the outbox is empty</sub></p>

**See "It's a match": it's a match**

<table><tr><td align="center" valign="top"><a href="images/s3-joel-E15.png"><img src="images/s3-joel-E15.png" width="300"></a><br><sub><b>Image 31</b>: It's a match without connection, read only</sub></td></tr></table>

<table><tr><td align="center" valign="top"><a href="images/s3-joel-E15b.jpeg"><img src="images/s3-joel-E15b.jpeg" width="300"></a><br><sub><b>Image 32</b>: It's a match offline: saved match with Aceptado and Actualizar necesita conexión</sub></td></tr></table>

**Connect Google: connect Google**

<table><tr><td align="center" valign="top"><a href="images/s3-joel-E16.jpeg"><img src="images/s3-joel-E16.jpeg" width="300"></a><br><sub><b>Image 33</b>: Connect Google disabled (reached from the schedule setup in the registration)</sub></td></tr></table>

**Take the table photo: create Open Table (photo only)**

<table><tr><td align="center" valign="top"><a href="images/s3-joel-E17a.jpeg"><img src="images/s3-joel-E17a.jpeg" width="300"></a><br><sub><b>Image 34</b>: The table is created with internet and the photo is taken</sub></td><td align="center" valign="top"><a href="images/s3-joel-E17b.jpeg"><img src="images/s3-joel-E17b.jpeg" width="300"></a><br><sub><b>Image 35</b>: Internet off and the app closed: the data is still saved</sub></td></tr></table>

**Rationale:** Login and Google need the back, so we explain it and offer a retry. The checks that repeat stop without a connection so they do not waste battery, and the other screens show what is saved. Accept and reject of the same request share one key, so there is only one decision per request.

#### 3.1.7 Miguel Cabrera: 5 screens

| Scenario | Screen | Strategy | What happens without a connection | Evidence |
|---|---|---|---|---|
| Create an account | register | **Network only** | A banner says "Necesitas conexión para crear tu cuenta; no perderás lo que escribiste", Create Account is off and there is a Reintentar button. What the student typed is kept in a draft, so it is back if the app closes. | Image 36, Image 37 |
| Choose interests | interests | **Cache falling back to network** | The catalog comes from memory or SQLite, and the network is asked only when nothing is saved. With the list on the screen, a banner says "Sin conexión · tus intereses se guardarán cuando vuelva" and the list stays. With nothing saved: "Sin conexión y aún no tenemos el catálogo de intereses; se cargará cuando vuelva la conexión". | Image 38 |
| Save the interests | interests | **Pending actions queue** | The notice "Tus intereses se guardarán cuando vuelva la conexión" appears, Continue says "Pendiente de enviar" and "Seguir al siguiente paso" shows. Only one action stays in the queue, and a new selection replaces the pending one. When the connection returns the row disappears and the interests are marked as sent. | Image 38, Image 39, Image 40, Image 44, Image 45 |
| Set up the schedule | schedule setup | **Works locally** | A banner says "Sin conexión · puedes importar tu horario más tarde", the Google card is off with "Conectar Google necesita conexión" and "Continuar más tarde" saves the step and opens the app. | Image 41, Image 42, Image 43 |
| Import from Google | Google import | **Network only** | A banner says "Sin conexión · no se puede importar tu horario", the title says "Importar tu horario necesita conexión" and the date of the last import is shown. Reintentar is off and turns on when the connection returns. | Image 46, Image 47 |
| Connect with the candidate | match found | **Works locally** + **Pending actions queue** | The candidate is already on the phone, so the screen opens. Connect Now says "Se enviará cuando vuelva la conexión" and the button says "Pendiente de enviar". One single row stays in the queue. When the connection returns the row disappears and the button says "Solicitud enviada". | Image 48, Image 49, Image 50, Image 51 |

**Evidence**

**Create an account: register**

<table><tr><td align="center" valign="top"><a href="images/s3-miguel-MC1.jpeg"><img src="images/s3-miguel-MC1.jpeg" width="300"></a><br><sub><b>Image 36</b>: Register without connection: banner, Create Account off and Reintentar, with the form filled</sub></td></tr></table>

<table><tr><td align="center" valign="top"><a href="images/s3-miguel-MC2.jpeg"><img src="images/s3-miguel-MC2.jpeg" width="300"></a><br><sub><b>Image 37</b>: The app was closed and opened again in airplane mode: the form comes back with what the student typed</sub></td></tr></table>

**Choose and save interests: interests**

<table><tr><td align="center" valign="top"><a href="images/s3-miguel-MC4.jpeg"><img src="images/s3-miguel-MC4.jpeg" width="300"></a><br><sub><b>Image 38</b>: Interests without connection: the list stays, Continue says Pendiente de enviar and Seguir al siguiente paso appears</sub></td></tr></table>

<p><a href="images/s3-miguel-MC5.png"><img src="images/s3-miguel-MC5.png" width="850"></a><br><sub><b>Image 39</b>: Outbox with one single row (user_interests_save)</sub></p>

<p><a href="images/s3-miguel-MC6.png"><img src="images/s3-miguel-MC6.png" width="850"></a><br><sub><b>Image 40</b>: Outbox after changing the selection and tapping Continue again: still one row, with the new interest ids in body</sub></p>

**Set up the schedule: schedule setup**

<table><tr><td align="center" valign="top"><a href="images/s3-miguel-MC8.jpeg"><img src="images/s3-miguel-MC8.jpeg" width="300"></a><br><sub><b>Image 41</b>: Schedule setup without connection: Google card off and Continuar más tarde</sub></td></tr></table>

<table><tr><td align="center" valign="top"><a href="images/s3-miguel-MC9a.jpeg"><img src="images/s3-miguel-MC9a.jpeg" width="300"></a><br><sub><b>Image 42</b>: After Continuar más tarde the student enters the app</sub></td></tr></table>

<p><a href="images/s3-miguel-MC9b.png"><img src="images/s3-miguel-MC9b.png" width="850"></a><br><sub><b>Image 43</b>: Preferences: onboarding_step is done</sub></p>

**Internet back: interests**

<p><a href="images/s3-miguel-MC7a.png"><img src="images/s3-miguel-MC7a.png" width="850"></a><br><sub><b>Image 44</b>: Internet back: the outbox is empty</sub></p>

<p><a href="images/s3-miguel-MC7b.png"><img src="images/s3-miguel-MC7b.png" width="850"></a><br><sub><b>Image 45</b>: Table user_interests: one row for each chosen interest, all with synced = 1</sub></p>

**Import from Google: Google import**

<table><tr><td align="center" valign="top"><a href="images/s3-miguel-MC10.jpeg"><img src="images/s3-miguel-MC10.jpeg" width="300"></a><br><sub><b>Image 46</b>: Google import without connection: banner, title, last import and Reintentar off</sub></td></tr></table>

<table><tr><td align="center" valign="top"><a href="images/s3-miguel-MC11a.jpeg"><img src="images/s3-miguel-MC11a.jpeg" width="300"></a><br><sub><b>Image 47</b>: Internet back: Reintentar is on</sub></td></tr></table>

**Connect with the candidate: match found**

<table><tr><td align="center" valign="top"><a href="images/s3-miguel-MC12.jpeg"><img src="images/s3-miguel-MC12.jpeg" width="300"></a><br><sub><b>Image 48</b>: Candidate without connection: banner and Pendiente de enviar</sub></td></tr></table>

<p><a href="images/s3-miguel-MC13.png"><img src="images/s3-miguel-MC13.png" width="850"></a><br><sub><b>Image 49</b>: Outbox: one single match_connect row</sub></p>

<table><tr><td align="center" valign="top"><a href="images/s3-miguel-MC14a.jpeg"><img src="images/s3-miguel-MC14a.jpeg" width="300"></a><br><sub><b>Image 50</b>: Internet back: the button says Solicitud enviada</sub></td></tr></table>

<p><a href="images/s3-miguel-MC14b.png"><img src="images/s3-miguel-MC14b.png" width="850"></a><br><sub><b>Image 51</b>: Internet back: the outbox is empty</sub></p>

**Rationale:** Creating the account and importing from Google need the back and Google, so we explain it and offer a retry, and the register form keeps what the student typed. The catalog almost never changes, so we use the saved one and ask the network only when nothing is saved. The interests and the match request go to the queue with one key each, so many taps send one action and the last selection replaces the pending one.

### 3.2 Kotlin

#### 3.2.1 Sofía Arias

#### 3.2.2 Daniela Martínez

---

## 4. Local Storage

### 4.1 Flutter

#### 4.1.1 Storage by person

| Storage | Sofía Morato | Joel Niño | Miguel Cabrera |
|---|---|---|---|
| **SQLite** | Classes, gaps, lists of Open Tables, table detail | Friends, friend requests, notifications, matches | Catalog of interests, interests of the user, candidates seen |
| **Hive** | Last recommendation of each user | Profile of the user and their gaps | Draft of the register form |
| **File** | Catalogs of activities and buildings (JSON) | Photo of the table | Result of the last Google import (JSON) |
| **SharedPreferences** | Last building, reminders switch | Last tab, path of the pending photo, favorite activity | Step of the onboarding |

#### 4.1.2 What each storage is

| Storage | What it is | We use it for |
|---|---|---|
| **SQLite** | A database on the phone with tables and queries. | Lists that we filter by user and replace as a whole. |
| **Hive** | A key-value database (NoSQL): one complete object for each key. | One object that we read by its key. |
| **File** | A file in a private folder of the app. | JSON and big files like photos. |
| **SharedPreferences** | Key-value pairs for small values. In the class: URLs, settings and paths. | One small value. |

To choose, we used the questions from the class. How much space? Our data is small. Private to the app? Yes. How reliable? We need it without a connection, so it must be local. What kind of data? Lists, one object, files or one value. Persistent or temporary? Persistent, except the photo, which we delete when the table is published. We did not use remote storage because it cannot be used without a connection.

#### 4.1.3 Why we chose each storage

| Who | Storage | Where | Why |
|---|---|---|---|
| Sofía | **SQLite** | Classes, gaps, lists and detail of tables | They are lists per user that are replaced as a whole with each answer, and the detail is looked up by id. |
| Sofía | **Hive** | Last recommendation | It is one complete object read by key and shown right away. |
| Sofía | **File** | Catalogs | They are JSON that almost never changes, and we use them for 24 hours. |
| Sofía | **SharedPreferences** | Last building, reminders switch | They are small single values. |
| Joel | **SQLite** | Friends, requests, notifications, matches | They are lists filtered by user. Each row keeps the object as JSON plus the columns we filter by, because the objects are nested. |
| Joel | **Hive** | Profile and gaps | Each one is an object read by key. With the gaps saved, Match knows the active gap without a connection. |
| Joel | **File** | Photo of the table | It is a big file, and we delete it when the table is published. |
| Joel | **SharedPreferences** | Last tab, path of the photo, favorite activity | They are small values. The favorite activity lets the wizard preselect it without a connection. |
| Miguel | **SQLite** | Catalog of interests, interests of the user, candidates seen | They are lists. The catalog is replaced as a whole with each answer. The interests of the user keep a flag (synced) that says if the back already has them. The candidate is saved with the id of its match. |
| Miguel | **Hive** | Draft of the register form | It is one object read by key (name, email, career and semester). The password is never saved, and the draft is deleted when the account is created. |
| Miguel | **File** | Result of the last Google import | It is a small JSON (date, success and message) that shows how the last import ended, even if it failed. |
| Miguel | **SharedPreferences** | Step of the onboarding | It is one small value, so the app knows where the student stopped. |

#### 4.1.4 General design

We use one SQLite database for the whole app. Each of us adds our own tables in one line, and they are created when the database opens, so we never needed migrations. Every row keeps the time it was saved.

**Rationale:** We use SQLite for lists we filter by user and replace as a whole, Hive for one complete object read by its key, files for JSON and big files like photos, and SharedPreferences for one small value. We save only after the network answered well, and saving never blocks the screen. We did not use only SharedPreferences because lists need to be filtered and replaced in a transaction, and we did not use only SQLite because one object read by its key (a recommendation, a profile) does not need tables or queries.

#### 4.1.5 Sofía Morato

| Data | Storage | Why | Evidence |
|---|---|---|---|
| Classes and gaps | **SQLite** | They are lists per user, replaced as a whole with each answer. | Image 52, Image 53 |
| Lists of Open Tables (all and mine) | **SQLite** | One table can be in both lists, so each list is saved and replaced on its own. | Image 54, Image 55 |
| Table detail and participants | **SQLite** | We look it up by id when the memory cache has nothing. | Image 56 |
| Last recommendation of each user | **Hive** | It is one complete object read by key, and it is shown right away. | Image 57 |
| Catalogs of activities and buildings (JSON) | **File** | They are JSON that almost never changes, so we use them for 24 hours. | Image 58 |
| Last building and the reminders switch | **SharedPreferences** | They are tiny values. | — |
|     Tests of the DAOs | | We tested that each list is replaced and read back, that "all" and "mine" are independent and that logout removes only that user's data. | Image 59 |
|     Code analysis | | We ran flutter analyze on the whole app: no errors and no warnings. | Image 60 |

**Evidence**

**Classes and gaps**

<p><a href="images/s3-sofia-S2.png"><img src="images/s3-sofia-S2.png" width="850"></a><br><sub><b>Image 52</b>: Table class_blocks with its rows and saved_at</sub></p>

<p><a href="images/s3-sofia-S3.png"><img src="images/s3-sofia-S3.png" width="850"></a><br><sub><b>Image 53</b>: Table gaps with its rows and saved_at</sub></p>

**Lists of Open Tables (all and mine)**

<p><a href="images/s3-sofia-S4.png"><img src="images/s3-sofia-S4.png" width="850"></a><br><sub><b>Image 54</b>: Table open_tables_cache, list ALL</sub></p>

<p><a href="images/s3-sofia-S5.png"><img src="images/s3-sofia-S5.png" width="850"></a><br><sub><b>Image 55</b>: Table open_tables_cache, list MINE</sub></p>

**Table detail and participants**

<p><a href="images/s3-sofia-S6.png"><img src="images/s3-sofia-S6.png" width="850"></a><br><sub><b>Image 56</b>: Table open_table_details</sub></p>

**Last recommendation of each user**

<p><a href="images/s3-sofia-S7.png"><img src="images/s3-sofia-S7.png" width="850"></a><br><sub><b>Image 57</b>: Hive: sofia_recommendations, the last recommendation of each user</sub></p>

**Catalogs of activities and buildings (JSON)**

<p><a href="images/s3-sofia-S8.png"><img src="images/s3-sofia-S8.png" width="850"></a><br><sub><b>Image 58</b>: Catalogs activities.json and buildings.json saved on the phone</sub></p>

**Tests of the DAOs**

<p><a href="images/s3-sofia-S1a.png"><img src="images/s3-sofia-S1a.png" width="850"></a><br><sub><b>Image 59</b>: Test of the DAOs (sofia_dao_test.dart): all 6 tests pass</sub></p>

On logout we delete what was saved for that user, so the next person on the phone does not see it. The catalogs stay because they are the same for everyone.

**Code analysis**

<p><a href="images/s3-analyze.png"><img src="images/s3-analyze.png" width="850"></a><br><sub><b>Image 60</b>: flutter analyze: no errors and no warnings (46 info messages about withOpacity, only the last ones are shown)</sub></p>

#### 4.1.6 Joel Niño

| Data | Storage | Why | Evidence |
|---|---|---|---|
| Friends, friend requests, notifications and matches | **SQLite** | They are lists filtered by user. Each row keeps the whole object as JSON plus the columns we filter by, because the objects are nested. One shared class serves the four tables. | Image 61, Image 62, Image 63, Image 64 |
| Profile of the user and their gaps | **Hive** | Each is one object read by key. With the gaps saved, the Match tab knows the active gap without a connection. | Image 65 |
| Photo of the table | **File** | A photo is a big file, and the camera leaves it in a temporary folder that the phone can clean. We delete it when the table is published. | Image 66, Image 67, Image 68, Image 69, Image 70 |
| Last tab, path of the pending photo and favorite activity | **SharedPreferences** | They are small single values. The favorite activity lets the wizard preselect it without a connection. | Image 71, Image 72, Image 73 |
|     Tests of the DAOs | | We tested that each list keeps only the rows of its user, with the nested data, the read flag of the notifications and the gap of the match. | Image 74 |
|     Code analysis | | Same analysis of the whole app: no errors and no warnings. | Image 60 |

**Evidence**

**Friends, friend requests, notifications and matches**

<p><a href="images/s3-joel-4a.jpeg"><img src="images/s3-joel-4a.jpeg" width="850"></a><br><sub><b>Image 61</b>: Table friends with user_id and saved_at</sub></p>

<p><a href="images/s3-joel-4b.jpeg"><img src="images/s3-joel-4b.jpeg" width="850"></a><br><sub><b>Image 62</b>: Table friend_requests with rows</sub></p>

<p><a href="images/s3-joel-5.jpeg"><img src="images/s3-joel-5.jpeg" width="850"></a><br><sub><b>Image 63</b>: Table notifications with is_read</sub></p>

<p><a href="images/s3-joel-6.jpeg"><img src="images/s3-joel-6.jpeg" width="850"></a><br><sub><b>Image 64</b>: Table matches with gap_id (filled when an invitation is received or accepted, or when Match is opened inside an active gap)</sub></p>

**Profile of the user and their gaps**

<p><a href="images/s3-joel-3.jpeg"><img src="images/s3-joel-3.jpeg" width="850"></a><br><sub><b>Image 65</b>: Hive: profile_id with the profile of the user</sub></p>

**Photo of the table**

<p><a href="images/s3-joel-8a-1.jpeg"><img src="images/s3-joel-8a-1.jpeg" width="850"></a><br><sub><b>Image 66</b>: File in pending_photos/</sub></p>

<table><tr><td align="center" valign="top"><a href="images/s3-joel-8a-2.jpeg"><img src="images/s3-joel-8a-2.jpeg" width="300"></a><br><sub><b>Image 67</b>: The photo taken in the wizard, seen on the phone</sub></td></tr></table>

<p><a href="images/s3-joel-8c.jpeg"><img src="images/s3-joel-8c.jpeg" width="850"></a><br><sub><b>Image 68</b>: The saved photo opened (the real image)</sub></p>

<p><a href="images/s3-joel-9a-1.jpeg"><img src="images/s3-joel-9a-1.jpeg" width="850"></a><br><sub><b>Image 69</b>: pending_photos/ empty after publishing the table</sub></p>

<table><tr><td align="center" valign="top"><a href="images/s3-joel-9a-2.jpeg"><img src="images/s3-joel-9a-2.jpeg" width="300"></a><br><sub><b>Image 70</b>: The published table with its photo, in My Open Tables</sub></td></tr></table>

**Last tab, path of the pending photo and favorite activity**

<p><a href="images/s3-joel-7a.jpeg"><img src="images/s3-joel-7a.jpeg" width="850"></a><br><sub><b>Image 71</b>: main_last_tab with value 2 and then value 1 after changing tab</sub></p>

<p><a href="images/s3-joel-8b.jpeg"><img src="images/s3-joel-8b.jpeg" width="850"></a><br><sub><b>Image 72</b>: Path of the pending photo in the preferences</sub></p>

<p><a href="images/s3-joel-9b.jpeg"><img src="images/s3-joel-9b.jpeg" width="850"></a><br><sub><b>Image 73</b>: Preferences without the photo path after publishing</sub></p>

**Tests of the DAOs**

<p><a href="images/s3-joel-1a.png"><img src="images/s3-joel-1a.png" width="850"></a><br><sub><b>Image 74</b>: Tests of the DAOs: the 4 tests pass</sub></p>

**Code analysis**

<p><a href="images/s3-analyze.png"><img src="images/s3-analyze.png" width="850"></a><br><sub><b>Image 60</b>: flutter analyze: no errors and no warnings (46 info messages about withOpacity, only the last ones are shown) (same image as in Sofía's code analysis)</sub></p>

#### 4.1.7 Miguel Cabrera

| Data | Storage | Why | Evidence |
|---|---|---|---|
| Catalog of interests | **SQLite** | It is a list replaced as a whole with each answer. It is read before asking the network. | Image 78, Image 79 |
| Interests chosen by the user | **SQLite** | One row for each interest, with a flag (synced) that is 0 while the choice waits in the queue and 1 when the back received it. | Image 80, Image 81 |
| Candidates seen | **SQLite** | The candidate shown is saved with the id of the match that was created, so it can be read later without asking the back. | Image 84, Image 85 |
| Draft of the register form | **Hive** | It is one object read by key. It has the name, email, career and semester, and never the password. It is deleted when the account is created. | Image 75, Image 76, Image 77 |
| Result of the last Google import | **File** | It is a small JSON in a folder of the app (imports/last_google_import.json) with the date, if it worked and the message. It is saved whether the import worked or failed. | Image 82, Image 83 |
| Step of the onboarding | **SharedPreferences** | It is one small value (onboarding_step: register, interests, schedule_setup, done). | Image 86, Image 87, Image 88, Image 89 |
|     Tests | | We tested the tables, the draft, the file of the import, the step of the onboarding and that the catalog is processed and shown. | Image 90 |
|     Code analysis | | Same analysis of the whole app: no errors and no warnings. | Image 91 |

**Evidence**

**Draft of the register form**

<table><tr><td align="center" valign="top"><a href="images/s3-miguel-MS9a.jpeg"><img src="images/s3-miguel-MS9a.jpeg" width="300"></a><br><sub><b>Image 75</b>: Register form filled (the password is typed but not saved)</sub></td></tr></table>

<p><a href="images/s3-miguel-MS2.png"><img src="images/s3-miguel-MS2.png" width="850"></a><br><sub><b>Image 76</b>: Hive: miguel_register_draft with name, email, career, semester and saved_at, and no password field</sub></p>

<p><a href="images/s3-miguel-MS3.png"><img src="images/s3-miguel-MS3.png" width="850"></a><br><sub><b>Image 77</b>: Hive after creating the account: the draft is deleted (no name or email)</sub></p>

**Catalog of interests**

<table><tr><td align="center" valign="top"><a href="images/s3-miguel-MS9b.jpeg"><img src="images/s3-miguel-MS9b.jpeg" width="300"></a><br><sub><b>Image 78</b>: Interests screen with the catalog loaded</sub></td></tr></table>

<p><a href="images/s3-miguel-MS4.png"><img src="images/s3-miguel-MS4.png" width="850"></a><br><sub><b>Image 79</b>: Table interests_catalog with its rows and saved_at</sub></p>

**Interests chosen by the user**

<table><tr><td align="center" valign="top"><a href="images/s3-miguel-MS9c.jpeg"><img src="images/s3-miguel-MS9c.jpeg" width="300"></a><br><sub><b>Image 80</b>: Schedule setup, reached after saving the interests with internet</sub></td></tr></table>

<p><a href="images/s3-miguel-MS5.png"><img src="images/s3-miguel-MS5.png" width="850"></a><br><sub><b>Image 81</b>: Table user_interests: one row for each chosen interest, all with synced = 1</sub></p>

**Result of the last Google import**

<table><tr><td align="center" valign="top"><a href="images/s3-miguel-MS9d.jpeg"><img src="images/s3-miguel-MS9d.jpeg" width="300"></a><br><sub><b>Image 82</b>: Google import screen</sub></td></tr></table>

<p><a href="images/s3-miguel-MS7.png"><img src="images/s3-miguel-MS7.png" width="850"></a><br><sub><b>Image 83</b>: last_google_import.json with date, success and message (it is saved whether the import worked or failed)</sub></p>

**Candidates seen**

<table><tr><td align="center" valign="top"><a href="images/s3-miguel-MS9e.jpeg"><img src="images/s3-miguel-MS9e.jpeg" width="300"></a><br><sub><b>Image 84</b>: Candidate found, before pressing Connect Now</sub></td></tr></table>

<p><a href="images/s3-miguel-MS8.png"><img src="images/s3-miguel-MS8.png" width="850"></a><br><sub><b>Image 85</b>: Table seen_candidates with the match_id of the created match</sub></p>

**Step of the onboarding**

<p><a href="images/s3-miguel-MS6a.png"><img src="images/s3-miguel-MS6a.png" width="850"></a><br><sub><b>Image 86</b>: Preferences: onboarding_step is register</sub></p>

<p><a href="images/s3-miguel-MS6b.png"><img src="images/s3-miguel-MS6b.png" width="850"></a><br><sub><b>Image 87</b>: Preferences: onboarding_step is interests</sub></p>

<p><a href="images/s3-miguel-MS6c.png"><img src="images/s3-miguel-MS6c.png" width="850"></a><br><sub><b>Image 88</b>: Preferences: onboarding_step is schedule_setup</sub></p>

<p><a href="images/s3-miguel-MS6d.png"><img src="images/s3-miguel-MS6d.png" width="850"></a><br><sub><b>Image 89</b>: Preferences: onboarding_step is done</sub></p>

**Tests of the storage**

<p><a href="images/s3-miguel-MS1a.png"><img src="images/s3-miguel-MS1a.png" width="850"></a><br><sub><b>Image 90</b>: Test of the storage of Miguel (miguel_storage_test.dart): all pass</sub></p>

**Code analysis**

<p><a href="images/s3-miguel-MS1b.png"><img src="images/s3-miguel-MS1b.png" width="850"></a><br><sub><b>Image 91</b>: flutter analyze: no errors and no warnings (only info messages)</sub></p>

### 4.2 Kotlin

#### 4.2.1 Sofía Arias

#### 4.2.2 Daniela Martínez

---

## 5. Multi-threading

### 5.1 Flutter

#### 5.1.1 Tools by person

| Tool | Sofía Morato | Joel Niño | Miguel Cabrera |
|---|---|---|---|
| **Isolate** | Filter and sort the schedule of the day | Compress the photo of the table | Normalize, remove duplicates and sort the catalog of interests |
| **Future with handler** | Abandonment report (no await) | Friend request, app opening | Connect with the candidate |
| **Future with handler and async/await** | Recommendations | Match | Load of the catalog of interests |
| **Stream** | Connection and light sensor | Queue, invitations, connection, waiting | Keys of the queue (interests and candidate) |
| **Future** | Location permission | — | Read the saved interests |

#### 5.1.2 What each tool is

Flutter runs our code on one main thread, which also draws the screen. A long task there makes the app lag. The class gives two ways to avoid it: do not wait on the main thread (Futures and Streams) and move heavy work away from it (Isolates).

| Tool | What it is | Where it runs |
|---|---|---|
| **Isolate** | A separate worker with its own memory and event loop. It talks by messages, so it only receives simple data. | In another isolate, at the same time as the screen. |
| **Future with handler** | A result that arrives later. `.then` runs if it worked and `.catchError` runs if it failed. We do not wait for it. | On the main thread, when it is free. |
| **Future with handler and async/await** | The same, but `await` pauses this function until the result arrives, because the next step needs it. | On the main thread, when it is free. |
| **Stream** | Many events over time. The screen listens and reacts to each one. | On the main thread. |
| **Future** | A result that arrives once, with one `await`. | On the main thread, when it is free. |

Only the isolate works in parallel. A Future or a Stream does not make the work faster: it only keeps the app from waiting and freezing.

#### 5.1.3 Why we chose each tool

| Who | Tool | Where | Why |
|---|---|---|---|
| Sofía | **Isolate** | Schedule of the day | Filtering, mixing and sorting by time is done away from the main thread, so it only draws. |
| Sofía | **Future with handler and async/await** | Recommendations | `await` waits for the answer (8 seconds at most), `.then` saves it in Hive and `.catchError` keeps the saved answer if the network fails. |
| Sofía | **Future with handler** | Leaving the wizard | The report is not awaited: the student leaves without waiting and a failure is handled with `.catchError`. |
| Sofía | **Stream** | Connection and light sensor | Both are events over time: reload the screens when the network returns and change the theme with the light. |
| Sofía | **Future** | Location permission | The dialog answers once. |
| Joel | **Isolate** | Photo of the table | Straightening, reducing to 1080 px and compressing an image is heavy, and the function only receives bytes. |
| Joel | **Future with handler and async/await** | Match | `await` waits for the active gap because the search needs it first. Then `.then` uses the result and `.catchError` avoids staying loading. |
| Joel | **Future with handler** | Friend request, app opening | The answer is handled with `.then` and `.catchError` instead of `await` with try/catch. |
| Joel | **Stream** | Queue, invitations, connection, waiting | They are events over time and the screens listen to them. |
| Miguel | **Isolate** | Catalog of interests | Removing accents, lower casing, removing duplicates and sorting a long catalog is work for the processor and would freeze the screen. The function only receives maps of numbers and text. |
| Miguel | **Future with handler and async/await** | Load of the catalog | `await` waits for the catalog because the screen needs it first. `.then` writes how many interests were loaded and `.catchError` shows the error and stops the spinner, without a try/catch. |
| Miguel | **Future with handler** | Connect with the candidate | `.then` saves the candidate seen when the request works and `.catchError` queues the request when the network fails. |
| Miguel | **Stream** | Keys of the queue | The queue publishes the pending keys each time it changes, and the screens listen to know when their action was sent. The subscription is cancelled in dispose. |
| Miguel | **Future** | Read the saved interests | The read of SQLite answers once, so one `await` is enough. |

#### 5.1.4 General design

Flutter has one main thread that draws the screen, and a long task there freezes the app. So we use Futures with handlers (or async/await) for things we wait for, Streams for events over time, and Isolates for heavy work. An isolate is a separate worker with its own memory and its own event loop (in Flutter we cannot create normal threads), so it only receives simple data and returns a result.

#### 5.1.5 Sofía Morato

| Tool | Where | What it does and why | Evidence |
|---|---|---|---|
| **Isolate** | Schedule screen | Today's classes and gaps are filtered, mixed and sorted by time in an isolate. It only receives maps of numbers and text. We did this so the main thread only draws the screen. | Image 92, Image 93, Image 94 |
| **Future with handler and async/await** | Recommendations | await waits for the answer, with an 8 second limit. .then saves it in Hive and shows it. .catchError keeps the saved answer if the network fails. | Image 95, Image 96 |
| **Future with handler** | Leaving the wizard | The abandonment report is not awaited. .catchError handles a failure, and the student leaves without waiting. | Image 97 |
| **Stream** | Connection and light sensor | The connection stream reloads the screens by itself. The light sensor stream changes to dark mode below 10 lux and to light mode above 30 lux. | Image 98, Image 99, Image 100, Image 101 |
| **Future** | Location permission | The permission dialog answers once, so one await is enough. | — |
|     Tests | Schedule and recommendations | We tested that the schedule is sorted, that errors are shown and that the saved recommendation stays when the network fails. | Image 102 |

**Evidence**

**Isolate: Schedule screen**

<p><a href="images/s3-sofia-SM2a.png"><img src="images/s3-sofia-SM2a.png" width="850"></a><br><sub><b>Image 92</b>: Isolate: the ViewModel sends the work from main and processSchedule runs in _RemoteRunner</sub></p>

<p><a href="images/s3-sofia-SM2b.png"><img src="images/s3-sofia-SM2b.png" width="850"></a><br><sub><b>Image 93</b>: Isolate.run in _buildTodayItems (look at the line <code>Isolate.run(() =&gt; processSchedule(payload))</code>: the work leaves the main thread here; the proof is the log in the previous image)</sub></p>

<p><a href="images/s3-sofia-SM2c.png"><img src="images/s3-sofia-SM2c.png" width="850"></a><br><sub><b>Image 94</b>: processSchedule, the top-level function that runs in the isolate (it only receives and returns simple data, so it can cross to the isolate)</sub></p>

**Future with handler and async/await: Recommendations**

<p><a href="images/s3-sofia-SM4a.png"><img src="images/s3-sofia-SM4a.png" width="850"></a><br><sub><b>Image 95</b>: Future with handler + await: recommendations (look at: <code>await</code> waits, <code>.then</code> saves in Hive, <code>.catchError</code> keeps what was saved; the proof is the test in the next image)</sub></p>

<p><a href="images/s3-sofia-SM4b.png"><img src="images/s3-sofia-SM4b.png" width="850"></a><br><sub><b>Image 96</b>: Test: cache then network, the saved answer stays when the network fails</sub></p>

**Future with handler: Leaving the wizard**

<p><a href="images/s3-sofia-SM3.png"><img src="images/s3-sofia-SM3.png" width="850"></a><br><sub><b>Image 97</b>: Future with handler, without await: the abandonment report (look at: there is no <code>await</code>, only <code>.catchError</code>, so the student leaves without waiting)</sub></p>

**Stream: Connection and light sensor**

<p><a href="images/s3-sofia-SM5a.png"><img src="images/s3-sofia-SM5a.png" width="850"></a><br><sub><b>Image 98</b>: Stream of the connectivity</sub></p>

<p><a href="images/s3-sofia-SM5b-code.png"><img src="images/s3-sofia-SM5b-code.png" width="850"></a><br><sub><b>Image 99</b>: Stream of the light sensor</sub></p>

<p><a href="images/s3-sofia-SM5b-dark.png"><img src="images/s3-sofia-SM5b-dark.png" width="850"></a><br><sub><b>Image 100</b>: Light sensor at 2 lux: dark theme</sub></p>

<p><a href="images/s3-sofia-SM5c-light.png"><img src="images/s3-sofia-SM5c-light.png" width="850"></a><br><sub><b>Image 101</b>: Light sensor at 30 lux: light mode (the app switches to light only above 30 lux, so at 30 it keeps the current mode)</sub></p>

**Tests: Schedule and recommendations**

<p><a href="images/s3-sofia-SM1a.png"><img src="images/s3-sofia-SM1a.png" width="850"></a><br><sub><b>Image 102</b>: Tests of the schedule and recommendations ViewModels</sub></p>

#### 5.1.6 Joel Niño

| Tool | Where | What it does and why | Evidence |
|---|---|---|---|
| **Isolate** | Table photo | The photo is straightened, reduced to 1080 px wide keeping its proportion and saved as JPEG quality 80, in an isolate. Doing this with an image is heavy, and the function only receives bytes. The log shows that the photo is taken in main and compressed in another isolate, and it went from 296.3 KB to 218.1 KB. | Image 103, Image 104 |
| **Future with handler and async/await** | Match | await waits for the active gap because the search needs it first. Then the match uses .then (use the result) and .catchError (do not stay loading). | Image 105, Image 106 |
| **Future with handler** | Friend request and app opening | The answer is handled with .then and .catchError instead of await with try/catch. | Image 107, Image 108, Image 109, Image 110, Image 111 |
| **Stream** | Queue, invitations, connection and waiting | Events that arrive over time, and the screens listen to them. | Image 112, Image 113, Image 114, Image 115 |
|     Tests | Photo, friends and match | We tested that the photo is reduced in an isolate and keeps its proportion, that the friend actions return true or false and that the match knows its state. | Image 116 |

**Evidence**

**Isolate: Table photo**

<p><a href="images/s3-joel-M2a.png"><img src="images/s3-joel-M2a.png" width="850"></a><br><sub><b>Image 103</b>: Isolate: takePhoto runs in main and compressPhoto in _RemoteRunner._remoteExecute. The photo weighs less after (296.3 KB to 218.1 KB)</sub></p>

<p><a href="images/s3-joel-M2b.jpeg"><img src="images/s3-joel-M2b.jpeg" width="850"></a><br><sub><b>Image 104</b>: Code of _compressPhoto with Isolate.run (look at the line <code>Isolate.run(() =&gt; compressPhoto(original))</code>; the proof is the log in the previous image)</sub></p>

**Future with handler and async/await: Match**

<p><a href="images/s3-joel-M4a.jpeg"><img src="images/s3-joel-M4a.jpeg" width="850"></a><br><sub><b>Image 105</b>: refresh() in match_view_model: Future with handler + async/await (look at: <code>await</code> for the active gap, then <code>.then</code> and <code>.catchError</code>; the proof is the test in the next image)</sub></p>

<p><a href="images/s3-joel-M4b.jpeg"><img src="images/s3-joel-M4b.jpeg" width="850"></a><br><sub><b>Image 106</b>: Test of the match ViewModel: 4 tests pass (the log lines come from the match screen)</sub></p>

**Future with handler: Friend request and app opening**

<p><a href="images/s3-joel-M3a.jpeg"><img src="images/s3-joel-M3a.jpeg" width="850"></a><br><sub><b>Image 107</b>: Future with handler in friends_view_model (look at <code>.then</code> and <code>.catchError</code>; the proofs are the three tests below)</sub></p>

<p><a href="images/s3-joel-M3b.jpeg"><img src="images/s3-joel-M3b.jpeg" width="850"></a><br><sub><b>Image 108</b>: Future with handler in main_view_model (look at <code>.then</code> and <code>.catchError</code>)</sub></p>

<p><a href="images/s3-joel-M3d.jpeg"><img src="images/s3-joel-M3d.jpeg" width="850"></a><br><sub><b>Image 109</b>: Test of the error path</sub></p>

<p><a href="images/s3-joel-M3e.jpeg"><img src="images/s3-joel-M3e.jpeg" width="850"></a><br><sub><b>Image 110</b>: Test of the success path</sub></p>

<p><a href="images/s3-joel-M3f.jpeg"><img src="images/s3-joel-M3f.jpeg" width="850"></a><br><sub><b>Image 111</b>: Tests send, accept and reject: both pass</sub></p>

**Stream: Queue, invitations, connection and waiting**

<p><a href="images/s3-joel-M5a.png"><img src="images/s3-joel-M5a.png" width="850"></a><br><sub><b>Image 112</b>: Stream in friends_view_model (keys of the queue)</sub></p>

<p><a href="images/s3-joel-M5b.png"><img src="images/s3-joel-M5b.png" width="850"></a><br><sub><b>Image 113</b>: Stream in main_view_model (invitation events)</sub></p>

<p><a href="images/s3-joel-M5c.png"><img src="images/s3-joel-M5c.png" width="850"></a><br><sub><b>Image 114</b>: Stream in match_view_model (connectivity)</sub></p>

<p><a href="images/s3-joel-M5d.png"><img src="images/s3-joel-M5d.png" width="850"></a><br><sub><b>Image 115</b>: Stream in waiting_view_model (polling)</sub></p>

**Tests: Photo, friends and match**

<p><a href="images/s3-joel-M1a.png"><img src="images/s3-joel-M1a.png" width="850"></a><br><sub><b>Image 116</b>: Tests of the photo isolate, the friends and the match: 15 tests pass</sub></p>

#### 5.1.7 Miguel Cabrera

| Tool | Where | What it does and why | Evidence |
|---|---|---|---|
| **Isolate** | Catalog of interests | The names are normalized (no accents, lower case), the duplicates are removed and the list is sorted in an isolate. It only receives maps of numbers and text. We did this so a long catalog never blocks the screen. The log shows that the work leaves from main and runs in another isolate. | Image 117, Image 118, Image 119, Image 120, Image 121 |
| **Future with handler and async/await** | Load of the catalog | await waits for the catalog. .then writes how many interests were loaded. .catchError saves the error and stops the spinner. | Image 122, Image 123 |
| **Future with handler** | Connect with the candidate | .then saves the candidate seen when the request works. .catchError queues the request when the network fails, with one single key. | Image 124, Image 125 |
| **Stream** | Keys of the queue | The queue publishes the pending keys and the screens of the interests and of the candidate listen to them. The subscription is cancelled in dispose. | Image 126, Image 127, Image 128 |
| **Future** | Read the saved interests | The read of SQLite answers once, so one await is enough. | Image 129 |
|     Code analysis | | Same analysis of the whole app: no errors and no warnings. | Image 91 |

**Evidence**

**Isolate: Catalog of interests**

<p><a href="images/s3-miguel-MM2a.png"><img src="images/s3-miguel-MM2a.png" width="850"></a><br><sub><b>Image 117</b>: Isolate.run in interests_view_model.dart (look at the line <code>Isolate.run(() =&gt; processInterests(raw))</code>: the work leaves the main thread here; the proof is the log below)</sub></p>

<p><a href="images/s3-miguel-MM2b.png"><img src="images/s3-miguel-MM2b.png" width="850"></a><br><sub><b>Image 118</b>: processInterests, the top-level function that runs in the isolate (it only receives and returns simple data, so it can cross to the isolate)</sub></p>

<p><a href="images/s3-miguel-MM2c.png"><img src="images/s3-miguel-MM2c.png" width="850"></a><br><sub><b>Image 119</b>: Isolate: the ViewModel sends the work from main and processInterests runs in _RemoteRunner._remoteExecute</sub></p>

<table><tr><td align="center" valign="top"><a href="images/s3-miguel-MM2d.jpeg"><img src="images/s3-miguel-MM2d.jpeg" width="300"></a><br><sub><b>Image 120</b>: The catalog on the screen: sorted and without duplicates</sub></td></tr></table>

<p><a href="images/s3-miguel-MM2e.png"><img src="images/s3-miguel-MM2e.png" width="850"></a><br><sub><b>Image 121</b>: Test of the processing: the function alone (it prints isolate: main because the test calls it directly) and the ViewModel, where processInterests runs in _RemoteRunner._remoteExecute</sub></p>

**Future with handler and async/await: Load of the catalog**

<p><a href="images/s3-miguel-MM3a.png"><img src="images/s3-miguel-MM3a.png" width="850"></a><br><sub><b>Image 122</b>: init() in interests_view_model: Future with handler + await (look at: <code>await</code> waits for the catalog, <code>.then</code> writes the log and <code>.catchError</code> stops the spinner)</sub></p>

<p><a href="images/s3-miguel-MM3b.png"><img src="images/s3-miguel-MM3b.png" width="850"></a><br><sub><b>Image 123</b>: The .then runs in the app: [Intereses] catálogo listo: 25 is written when the catalog ends loading</sub></p>

**Future with handler: Connect with the candidate**

<p><a href="images/s3-miguel-MM4a.png"><img src="images/s3-miguel-MM4a.png" width="850"></a><br><sub><b>Image 124</b>: Future with handler in connect() of match_found_view_model (look at <code>.then</code>, which saves the candidate, and <code>.catchError</code>, which queues the request)</sub></p>

<p><a href="images/s3-miguel-MM4b.png"><img src="images/s3-miguel-MM4b.png" width="850"></a><br><sub><b>Image 125</b>: Test: the candidate is saved with the id of the match (success path) and many taps without network leave one pending action (error path)</sub></p>

**Stream: Keys of the queue**

<p><a href="images/s3-miguel-MM5a.png"><img src="images/s3-miguel-MM5a.png" width="850"></a><br><sub><b>Image 126</b>: Stream in interests_view_model: the subscription to the pending keys of the queue</sub></p>

<p><a href="images/s3-miguel-MM5b.png"><img src="images/s3-miguel-MM5b.png" width="850"></a><br><sub><b>Image 127</b>: The subscription is cancelled in dispose, so nothing is left listening</sub></p>

<p><a href="images/s3-miguel-MM5c.png"><img src="images/s3-miguel-MM5c.png" width="850"></a><br><sub><b>Image 128</b>: Stream in match_found_view_model: subscription (line 68) and cancel (line 137), for the Pendiente de enviar button</sub></p>

**Future: Read the saved interests**

<p><a href="images/s3-miguel-MM6.png"><img src="images/s3-miguel-MM6.png" width="850"></a><br><sub><b>Image 129</b>: Future in _loadSelection of interests_view_model (look at: a single <code>await</code> reads the saved interests of the user from SQLite, and the function ends when the read ends)</sub></p>

**What the code does:** `_loadSelection()` is a Future that reads from SQLite the interests this student already chose, so the screen can show them selected. It returns at once if there is no user yet or if the student already chose something on this screen, so it never overwrites a new choice. Then one `await` waits for the read (`getAllForUser`) and adds the ids to the selection. If the read fails, the `catch` only writes a log and the screen still opens. We use a simple Future because the read answers once: there are no events over time (that would be a Stream) and nothing heavy to move away from the main thread (that would be an Isolate).

**Code analysis**

<p><a href="images/s3-miguel-MS1b.png"><img src="images/s3-miguel-MS1b.png" width="850"></a><br><sub><b>Image 91</b>: flutter analyze: no errors and no warnings (only info messages) (same image as in Local Storage)</sub></p>

### 5.2 Kotlin

#### 5.2.1 Sofía Arias

#### 5.2.2 Daniela Martínez

---

## 6. Caching

### 6.1 Flutter

#### 6.1.1 Caches by person

| Piece | Sofía Morato | Joel Niño | Miguel Cabrera |
|---|---|---|---|
| **LRU cache with an expiry policy** | Table details | Friend searches | Catalog of interests |
| **Image cache** | Avatars of the creators | Photos of the tables | Avatar of the candidate |

#### 6.1.2 What each piece is

In the class, a cache is data kept close to avoid slow work (a long computation or a request to the backend). Its benefits are a faster app, less internet data, less load on the server and a better offline experience. Our caches are temporal: they expire.

| Piece | What it is |
|---|---|
| **LRU cache** | A memory map with a limited number of entries. When it is full, the entry used least recently leaves, because an entry used more now is more likely to be used again. A small limit means many evictions, and a big one uses too much memory. |
| **Expiry policy** | Decides how long each entry lives. Ours is `ValueBasedExpiry`: the time depends on the data. The base also has fixed and sliding expiry, which are tested but no screen uses. |
| **Image cache** | The library `cached_network_image` keeps each image in memory and on disk, and asks the network only if it is not there (cache falling back to network). |
| **HIT** | The entry was in memory and had not expired. We use it directly, without touching SQLite or the network. |
| **MISS** | The entry was not there, had expired or had been removed. We look in SQLite and then in the network, and we save the result. |

The order is always memory (LRU), then SQLite, then network. A HIT stops the search at the first step. The images do not print HIT or MISS, so their evidence is the photo in airplane mode.

| In the log | What it proves |
|---|---|
| `MISS` and then `HIT` of the same key | The first read filled the cache and the second one came from memory. |
| `hits` goes up and `misses` does not | The cache is being used. |
| `expired=1` | An entry died by time and the next read was a MISS. |
| `evicted=1` | The limit was reached and the least recently used entry left. |
| `removed=1` | The entry was removed on purpose (for example when joining a table) and the next read was a MISS. |

The log has the form `[LRU name] hits=… misses=… size=n/max expired=… evicted=… removed=…`. Sofía's console writes ACIERTO and FALLO, which mean HIT and MISS. Joel's and Miguel's write HIT and MISS.

| Cache | A HIT is | A MISS is | What it is for |
|---|---|---|---|
| Table details (Sofía) | The table was seen recently, so it is shown without SQLite or the network. | First time, expired, the student joined or left, or the limit of 20 removed it. | Going back to a table is instant, and the detail refreshes when it may have changed. |
| Friend searches (Joel) | That text was searched less than 3 minutes ago (30 seconds if nobody was found). | New text, expired, or removed by the limit of 15. | Avoids one request for each letter when typing, deleting and typing again. |
| Catalog of interests (Miguel) | The catalog was in memory and had not expired (less than 1 hour, or 30 seconds if it was empty), so it is used without SQLite or the network. | First time, or expired. It is read from SQLite and the network is asked only if nothing is saved. | Opening the screen again is instant and does not repeat the work of the isolate, which only runs on a MISS. |

#### 6.1.3 Why capacity and time

| Who | Cache | Capacity | Time of life |
|---|---|---|---|
| Sofía | **LRU, table details** | 20 entries: in one gap a student looks at 5 to 10 tables and goes back and forth. | At most 5 minutes, because people join and leave all the time. Less if the table is about to end (never under 30 seconds). 15 minutes if it already ended, because it does not change. |
| Joel | **LRU, friend searches** | 15 entries: each text is an entry ("a", "an", "ana" are three) and each one is a short list. | 3 minutes with results. 30 seconds with none, because a new user can appear soon. |
| Sofía | **Image cache, avatars** | Decided by the library. | They stay in memory and on disk, with a placeholder while loading and the initials if it fails. They show without a connection after being seen once. |
| Joel | **Image cache, photos** | Decided by the library. | The same, with a camera icon if it fails and was never saved. Open tables, my tables and the detail use it. |
| Miguel | **LRU, catalog of interests** | 1 entry: there is only one catalog, so a single key is enough. | 1 hour with interests, because the back almost never adds an interest. 30 seconds when it is empty, because an empty answer is probably incomplete and it is asked again soon. |
| Miguel | **Image cache, avatar** | Decided by the library. | The avatar of the candidate stays in memory and on disk, with a spinner while loading and the initial if it fails or has no photo. It shows without a connection after being seen once. |

#### 6.1.4 Timelines

**Table detail (Sofía)**

| When it is saved | How long it lives | What happens next |
|---|---|---|
| Table that ends in 2 hours | 5 minutes (the maximum) | After 5 minutes the read is a MISS (`expired=1`) and it is requested again. |
| Table that ends in 2 minutes | 2 minutes | It expires when the table ends. |
| Table that ends in 10 seconds | 30 seconds (the minimum) | It never lives less than 30 seconds. |
| Table already COMPLETED | 15 minutes | It does not change, so it is kept longer. |
| The student joins or leaves | Removed at once | The table leaves the cache (`removed=1`) and the next read is a MISS. |

**Friend search (Joel)**

| Time | With results | With no results |
|---|---|---|
| 0 s | MISS, saved | MISS, saved |
| 20 s | HIT | HIT |
| 31 s | HIT | MISS (`expired`) |
| 3 min 1 s | MISS (`expired`) | — |
| A 16th different search | The least recently used one leaves (`evicted=1`) | Same |
**Catalog of interests (Miguel)**

| Time | With interests | Empty |
|---|---|---|
| 0 s | MISS, saved | MISS, saved |
| 20 s | HIT | HIT |
| 31 s | HIT | MISS (`expired=1`) |
| 59 min | HIT | — |
| 61 min | MISS (`expired=1`) | — |

#### 6.1.5 General design: LRU cache with an expiry policy

Our LRU (shared by Sofía, Joel and Miguel, the expiry policy is Joel's) keeps recent data in memory. It uses a LinkedHashMap, which remembers the order, so finding an entry, marking it as recent and removing the oldest are all O(1). When it is full, the oldest entry leaves. The expiry policy decides how long each entry lives, so the time can depend on the data. We always look in memory first, then SQLite, then the network. We chose a small capacity on purpose, because memory is limited, and a map that remembers the order instead of a plain list so that nothing has to be searched one by one. A cache is not local storage: it lives in memory and can be lost.

#### 6.1.6 Sofía Morato

| What | Parameters and why | Evidence |
|---|---|---|
|     LRU of table details | 20 entries, because in one gap a student looks at about 5 to 10 tables and goes back and forth, so 20 covers the whole session. The time depends on the table: at most 5 minutes, because people join and leave all the time; less if the table is about to end (never under 30 seconds); and 15 minutes if the table already ended, because it does not change. Joining or leaving removes that table from the cache. | Image 130, Image 131, Image 132, Image 133, Image 134, Image 135, Image 136 |
|     Image cache of avatars | The avatar of the creator is kept in memory and on disk. It shows a placeholder while loading and the initials if it fails, and it still shows without a connection after it was seen once. | Image 8 |

**Evidence**

**LRU of table details**

<p><a href="images/s3-sofia-SC1a.png"><img src="images/s3-sofia-SC1a.png" width="850"></a><br><sub><b>Image 130</b>: Unit tests of the table detail and its LRU cache: all pass</sub></p>

<p><a href="images/s3-sofia-SC2a.png"><img src="images/s3-sofia-SC2a.png" width="850"></a><br><sub><b>Image 131</b>: Console log of the LRU: FALLO (miss) the first time</sub></p>

<p><a href="images/s3-sofia-SC2b.png"><img src="images/s3-sofia-SC2b.png" width="850"></a><br><sub><b>Image 132</b>: Console log of the LRU: ACIERTO (hit) the second time</sub></p>

<p><a href="images/s3-sofia-SC3.png"><img src="images/s3-sofia-SC3.png" width="850"></a><br><sub><b>Image 133</b>: Invalidation after joining or leaving: removed=1</sub></p>

<p><a href="images/s3-sofia-SC4a.png"><img src="images/s3-sofia-SC4a.png" width="850"></a><br><sub><b>Image 134</b>: Limit of 20 entries: size=20/20</sub></p>

<p><a href="images/s3-sofia-SC4b.png"><img src="images/s3-sofia-SC4b.png" width="850"></a><br><sub><b>Image 135</b>: Eviction of the oldest entry: evicted=1 and then evicted=2</sub></p>

<p><a href="images/s3-sofia-SC5.png"><img src="images/s3-sofia-SC5.png" width="850"></a><br><sub><b>Image 136</b>: Dynamic expiry according to the state of the table (detailExpiry tests)</sub></p>

**Image cache of avatars**

<table><tr><td align="center" valign="top"><a href="images/s3-sofia-SE4b-SC6.jpeg"><img src="images/s3-sofia-SE4b-SC6.jpeg" width="300"></a><br><sub><b>Image 8</b>: Open Tables without connection: last building and avatars shown from the cache (same image as in "See the Open Tables")</sub></td></tr></table>

#### 6.1.7 Joel Niño

| What | Parameters and why | Evidence |
|---|---|---|
|     LRU of friend searches | 15 entries, because each searched text is an entry and typing "a", "an", "ana" makes three, so 15 covers several searches and each one is only a short list. The time depends on the result: 3 minutes with results and 30 seconds with none, because a new user can appear soon. | Image 137, Image 138, Image 139, Image 140, Image 141 |
|     Image cache of table photos | The photo is kept in memory and on disk, with a placeholder while loading and a camera icon if it fails and was never saved. Open tables, my tables and the detail all use it. | Image 142, Image 143 |
|     Tests of the LRU cache, expiry policies and friend search | We tested that the least recently used entry leaves first, that each policy expires entries as expected and that a search is cached with its own time. | Image 144 |

**Evidence**

**LRU of friend searches**

<p><a href="images/s3-joel-C2.jpeg"><img src="images/s3-joel-C2.jpeg" width="850"></a><br><sub><b>Image 137</b>: MISS and then HIT of the searches l, li, lin, lina</sub></p>

<p><a href="images/s3-joel-C3a.jpeg"><img src="images/s3-joel-C3a.jpeg" width="850"></a><br><sub><b>Image 138</b>: Search without results: MISS and then HIT</sub></p>

<p><a href="images/s3-joel-C3b-1.png"><img src="images/s3-joel-C3b-1.png" width="850"></a><br><sub><b>Image 139</b>: After more than 30 seconds the empty searches expired (expired=1, 2, 3)</sub></p>

<p><a href="images/s3-joel-C3b-2.png"><img src="images/s3-joel-C3b-2.png" width="850"></a><br><sub><b>Image 140</b>: After 3 minutes the searches with results expired</sub></p>

<p><a href="images/s3-joel-C4.png"><img src="images/s3-joel-C4.png" width="850"></a><br><sub><b>Image 141</b>: More than 15 different searches: size=15/15 and evicted=1</sub></p>

**Image cache of table photos**

<table><tr><td align="center" valign="top"><a href="images/s3-joel-C5a.jpeg"><img src="images/s3-joel-C5a.jpeg" width="300"></a><br><sub><b>Image 142</b>: Photo of a table with internet</sub></td><td align="center" valign="top"><a href="images/s3-joel-C5b.jpeg"><img src="images/s3-joel-C5b.jpeg" width="300"></a><br><sub><b>Image 143</b>: The same photo in airplane mode, loaded from the cache</sub></td></tr></table>

**Tests: LRU cache, expiry policies and friend search**

<p><a href="images/s3-joel-C1a.png"><img src="images/s3-joel-C1a.png" width="850"></a><br><sub><b>Image 144</b>: Tests of the LRU cache, the expiry policies and the friend search: 28 tests pass</sub></p>

#### 6.1.8 Miguel Cabrera

| What | Parameters and why | Evidence |
|---|---|---|
|     LRU of the catalog of interests | 1 entry, because there is only one catalog and a single key is enough. The time depends on the data (the rule is catalogExpiry): 1 hour if the catalog has interests, because the back almost never adds one, and 30 seconds if it is empty, because an empty answer is probably incomplete and it is asked again soon. The order is memory, SQLite and then the network. | Image 145, Image 146, Image 147, Image 148, Image 149 |
|     Image cache of the avatar | The avatar of the candidate is kept in memory and on disk with cached_network_image. It shows a spinner while loading and the initial if it fails or has no photo, and it still shows without a connection after it was seen once. | Image 150, Image 151 |
|     Code analysis | Same analysis of the whole app: no errors and no warnings. | Image 91 |

We cannot wait 1 hour or 30 seconds in the app to see the catalog expire, so the expiry is proven by two kinds of tests: ours (MK3), which uses the real rule catalogExpiry with the times reduced to milliseconds, and the tests of the shared LRU (MK6), which prove the expiry itself.

**Evidence**

**LRU of the catalog of interests**

<p><a href="images/s3-miguel-MK2.png"><img src="images/s3-miguel-MK2.png" width="850"></a><br><sub><b>Image 145</b>: Test: the order of the query. The catalog comes from SQLite without asking the network when it is saved; with nothing saved the network is asked once; the second time the screen opens it is a HIT</sub></p>

<p><a href="images/s3-miguel-MK3.png"><img src="images/s3-miguel-MK3.png" width="850"></a><br><sub><b>Image 146</b>: Test: the rule of expiry. 1 hour with interests and 30 seconds when empty, and an empty catalog expires before one with interests (same rule, times scaled to milliseconds)</sub></p>

<p><a href="images/s3-miguel-MK4a.png"><img src="images/s3-miguel-MK4a.png" width="850"></a><br><sub><b>Image 147</b>: Console of the app: MISS the first time the interests screen opens (hits=0 misses=1)</sub></p>

<p><a href="images/s3-miguel-MK4b.png"><img src="images/s3-miguel-MK4b.png" width="850"></a><br><sub><b>Image 148</b>: Console of the app: HIT the second time, in the same session (hits=1 misses=1 size=1/1)</sub></p>

<p><a href="images/s3-miguel-MK6.png"><img src="images/s3-miguel-MK6.png" width="850"></a><br><sub><b>Image 149</b>: Tests of the shared LRU and its expiry (not written by Miguel): an entry expires after its time, an expired read is a MISS and counts as expired</sub></p>

**Image cache of the avatar**

<table><tr><td align="center" valign="top"><a href="images/s3-miguel-MK5a.jpeg"><img src="images/s3-miguel-MK5a.jpeg" width="300"></a><br><sub><b>Image 150</b>: Candidate with the avatar loaded, with internet</sub></td></tr></table>

<table><tr><td align="center" valign="top"><a href="images/s3-miguel-MK5b.jpeg"><img src="images/s3-miguel-MK5b.jpeg" width="300"></a><br><sub><b>Image 151</b>: The same screen in airplane mode: banner and the avatar still shown from the cache</sub></td></tr></table>

**Code analysis**

<p><a href="images/s3-miguel-MS1b.png"><img src="images/s3-miguel-MS1b.png" width="850"></a><br><sub><b>Image 91</b>: flutter analyze: no errors and no warnings (only info messages) (same image as in Local Storage)</sub></p>

### 6.2 Kotlin

#### 6.2.1 Sofía Arias

#### 6.2.2 Daniela Martínez

---

## 7. Ethics Video

**Video link:**

---

## 8. Repository Evidence and Collaboration

**Sofía Morato and Joel Niño.** In Sprint 3 we worked with one branch per topic, named `Sprint3-{Member}-{Topic}-{FRONT or BACK}`. We did the same topics in the same order, because each one uses the one before: Storage, Eventual Connectivity, Caching and Multithreading (Sofía also did the shared Base first), then the LRU expiry policy and the BQ branches. Each topic reached `main` through its own pull request, and a teammate other than the author always merged it: Sofía's were merged by Joel or Miguel, and Joel's by Sofía. In total, 18 pull requests in the Flutter repository (#43 to #61, except #45) and 6 in the backend (#87, #88, #89, #91, #92 and #94) were merged. Each commit says what the branch adds, for example "Eventual Connectivity: Offline support for Sofia view" or "Sprint 3 Joel caching (LRU in memory for friend search, image cache on disk for open table photos)". Each pull request has a description of what it changes, and the last one (#61) also lists how to test it on a phone and reports that the 109 tests of the app pass and that the code analysis has no errors. The work is tracked on the Kanban board of each repository, linked above.

**Miguel Cabrera:** In Sprint 3 we worked with one branch per topic, named `Sprint3-Miguel-{Topic}-FRONT` (or `-BACK`). The Flutter topics were Storage, Eventual Connectivity, Caching and Multithreading, in that order because each one uses the one before, and they reached `main` through pull requests #62 to #65. Then came `Sprint3-Miguel-LRU-Expiry-FRONT`, which gives the catalog of interests its own expiry rule on top of the shared LRU, and `Sprint3-Miguel-BQ10-type3-BACK` for BQ 10 (pull request #96 in the backend). Each commit has one short sentence that says what it adds. The work is tracked on the Kanban board of each repository, linked above.

**Sofía Arias:**

**Daniela Martínez:**

**Nicolás Godoy:**










