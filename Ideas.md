## High performance Architecture

1. Separate UI `imlui-js` with [webhooks](https://zapier.com/blog/what-are-webhooks/) programmed in React Tailwind or similar and hosted via `webpack-cli serve --mode=production` or similar, implementing the following logic:
   1. If neither session-token-cookie nor access-token-cookie is present send `GET start-r-session` to backend server and display "Connecting to IMLUI Server ..." or something
   2. After session-token is retrieved, store session-token as cookie. Now user can interact with the API as unauthenticated user or he can authenticate himself via `GET access-token ? username=x & password=y`. In that case
      1. The retrieved access-token is stored as cookie.
      2. The latest app-state of that user (URL encoded) is retrieved with `GET app-state`
      3. The private plus the personal `session-process`.
      4. TO BE CONTINUED
2. Separate backend `imlserver`, programmed with R `plumber`, `breakr` or [fiery](https://fiery.data-imaginist.com/index.html) OR separate backend `imlservjs` programmed in Type-/Javascript, implementing the following API:
   1. `GET start-session"` --> starts new R process which listens on `"https://.../<session-token>"` for commands and returns session-token (to be stored as cookie)
   2. `GET stop-session ? session-token=<session-token>"` --> stops the R process (automatically called when browser session, i.e., tab, is closed)
   3. `GET login ? username=asdf & password=qwer"` --> returns access_token (to be stored as cookie)
   4. `GET start-private-session?session-token=<session-token>"` --> stops the R process (automatically called when browser session, i.e., tab, is closed)
   5. `GET login?username=asdf&password=qwer"` --> returns access_token (to be stored as cookie)
   6. `GET get-fep?session-token=<session-token>&access-token=<asdf>&"`

## Improve current architecture

Create separate environments for process data, e.g. `pdat` and session data, e.g. `sdat`. Then replace list of reactives for datasets with normal functions. The normal function stores the dataset in `pdat` if not yet available and then returns it. If already available, it directly returns it. Furthermore it stores the timestamp of the last access to that dataset. When a session is closed, datasets that haven't been used for 7 days or longer get deleted.

## Naming Conventions

```txt
M  <- Vector of Model Names                         [lamis,             tric,            ...]
MF  <- List of Vectors of Feature Names             [lamis=(MYC, BCR1), tric=(ABC, DEF), ...]
MP  <- List of Vectors of Parameter Values          [lamis=(0.1, -1.3), tric=(2, 3),     ...]
D   <- Vector of Dataset Names                      [lamis_test,             lamis_train,             ...]
DS  <- List of Vectors of Sample Names              [lamis_test=(s1, s2),    lamis_train=(a1, a2),    ...]
DF  <- List of Vectors of Feature Names             [lamis_test=(ABC, BCL2), lamis_train=(ABC, BCL2), ...]
DX  <- List of Dataframes of covariate values       [lamis_test= data.frame(ABC=c(s1=2, s2=3), BCL2=c(a1=3, a2=4)), .]
MDY <- Dataframe of Dataframes of prediction values
 ___________________________________________
|       | (Models)lamis_test1 | tric_train  |
|_______|_____________________| ____________|
|(Data- |  _________________  |  _________  |
| sets) | |  | classA|classB| | |   | A| B| |
|       | |s1| 0.7   |0.3   | | |x12| 0| 1| |
|lamis  | |s2| 0.2   |0.8   | | |x14| 0| 1| |
|       | |_________________| | |_________| |
|       |  _________________  |  _________  |
| tric  | |  | Score        | | |   | Sc. | |
|       | |s1|   122        | | |x12|  40 | |
|       | |s2|    88        | | |x14|  30 | |
|       | |_________________| | |_________| |
|_______|_____________________|_____________|
```

## Actors in Math Notation

* $\mathcal{N} = \{\bm{n}_1, \bm{n}_2, ..., \bm{n}_{n_\mathcal{N}}\}$: Set of new/unknown app users, i.e. users without a corresponding entry in [Database](#database)
* $\mathcal{K} = \{\bm{k}_1, \bm{k}_2, ..., \bm{k}_{n_\mathcal{K}}\}$: Set of known app users without admin rights for the imlui app, i.e. users with a corresponding entry in database $D$ but without belonging to group "admin"
* $\mathcal{A} = \{\bm{a}_1, \bm{a}_2, ..., \bm{a}_{n_\mathcal{A}}\}$: Set of known app users with admin rights for the imlui app, i.e. users with a corresponding entry in database $D$ that belong to group "admin"
* $\mathcal{R} = \{\bm{r}_1, \bm{r}_2, ..., \bm{r}_{n_\mathcal{R}}\}$: Set of local root users, i.e. users with root access to the machine were the imlui app will gets hosted
* $\mathcal{U} = \mathcal{N} \cup \mathcal{K} \cup \mathcal{A} = \{\bm{u}_1, \bm{u}_2, ..., \bm{u}_{n_\mathcal{N} + n_\mathcal{K} + n_\mathcal{A}}\}$: Set of all app users
* $\bm{M}$: Hostmachine, i.e. machine where the imlui app will be started
* $\bm{C}$: Config file, e.g. `~/.config/imlui/imlui_config.yml` (must be located on hostmachine $\bm{M}$)
* $\bm{R}$: Main R process
* __HTTPUV__: HTTPUV Webserver process
* $\bm{S}$: Unix domain socket used for communication between __HTTPUV__ and $\bm{R}$
* $\bm{W}$: Web socket used for communication between $\bm{B}$ and __HTTPUV__