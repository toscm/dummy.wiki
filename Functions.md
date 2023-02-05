**⚠️Technical section**: this file is only relevant for IMLUI developers and people that want to understand the internal details of IMLUI.

**🛠️TODO**: generate this whole file completely automatically from code.

## Table of Contents <!-- omit in toc -->

- [app\_\_app](#app__app)
- [app\_\_serve](#app__serve)
- [app\_\_server](#app__server)
- [app\_\_ui](#app__ui)
- [browser\_\_Browser](#browser__browser)
- [cli\_\_cli](#cli__cli)
- [cli\_\_runserver](#cli__runserver)
- [cli\_\_visualize](#cli__visualize)
- [config\_\_config](#config__config)
- [db\_\_DB](#db__db)
- [dyn\_\_activate\_func\_tracing](#dyn__activate_func_tracing)
- [dyn\_\_mocks](#dyn__mocks)
- [hndl\_\_btn\_\_login\_auth\_spang\_lab](#hndl__btn__login_auth_spang_lab)
- [hndl\_\_btn\_\_login\_github](#hndl__btn__login_github)
- [hndl\_\_btn\_\_login\_gitlab\_spang\_lab](#hndl__btn__login_gitlab_spang_lab)
- [hndl\_\_btn\_\_login\_gitlab](#hndl__btn__login_gitlab)
- [hndl\_\_btn\_\_login\_google](#hndl__btn__login_google)
- [hndl\_\_btn\_\_login](#hndl__btn__login)
- [hndl\_\_btn\_\_logout](#hndl__btn__logout)
- [hndl\_\_exit](#hndl__exit)
- [hndl\_\_oauth\_\_auth\_spang\_lab](#hndl__oauth__auth_spang_lab)
- [hndl\_\_oauth\_\_github](#hndl__oauth__github)
- [hndl\_\_oauth\_\_gitlab\_spang\_lab](#hndl__oauth__gitlab_spang_lab)
- [hndl\_\_oauth\_\_gitlab](#hndl__oauth__gitlab)
- [hndl\_\_oauth\_\_google](#hndl__oauth__google)
- [hndl\_\_oauth](#hndl__oauth)
- [hndl\_\_sc\_\_auth\_completed](#hndl__sc__auth_completed)
- [hndl\_\_sc\_\_client\_data](#hndl__sc__client_data)
- [hndl\_\_sc\_\_login\_cookie](#hndl__sc__login_cookie)
- [hndl\_\_sc\_\_user\_id](#hndl__sc__user_id)
- [html\_\_col](#html__col)
- [html\_\_inp](#html__inp)
- [html\_\_internal\_anchor](#html__internal_anchor)
- [html\_\_navbar\_\_anchor](#html__navbar__anchor)
- [html\_\_navbar\_\_collapse\_button](#html__navbar__collapse_button)
- [html\_\_navbar\_\_header](#html__navbar__header)
- [html\_\_navbar\_\_item](#html__navbar__item)
- [html\_\_navbar\_\_left](#html__navbar__left)
- [html\_\_navbar\_\_menu](#html__navbar__menu)
- [html\_\_navbar\_\_right](#html__navbar__right)
- [html\_\_navbar\_\_submenu](#html__navbar__submenu)
- [html\_\_navbar](#html__navbar)
- [html\_\_row](#html__row)
- [html\_\_sidebar\_analyze](#html__sidebar_analyze)
- [html\_\_tab\_settings](#html__tab_settings)
- [html\_\_tab](#html__tab)
- [html\_\_tabset](#html__tabset)
- [init\_\_const](#init__const)
- [init\_\_hndl\_\_bookmark](#init__hndl__bookmark)
- [init\_\_hndl\_\_btn](#init__hndl__btn)
- [init\_\_hndl\_\_exit](#init__hndl__exit)
- [init\_\_hndl\_\_sc](#init__hndl__sc)
- [init\_\_hndl\_\_su](#init__hndl__su)
- [init\_\_hndl](#init__hndl)
- [init\_\_outputs](#init__outputs)
- [init\_\_rs\_\_accessible\_dataset\_ids](#init__rs__accessible_dataset_ids)
- [init\_\_rs\_\_accessible\_model\_ids](#init__rs__accessible_model_ids)
- [init\_\_rs\_\_dataset](#init__rs__dataset)
- [init\_\_rs\_\_model](#init__rs__model)
- [init\_\_rs\_\_prediction](#init__rs__prediction)
- [init\_\_rs\_\_size](#init__rs__size)
- [init\_\_rs](#init__rs)
- [init\_\_rvs](#init__rvs)
- [plot\_\_fep](#plot__fep)
- [plot\_\_msdp](#plot__msdp)
- [plot\_\_php](#plot__php)
- [render\_\_svg](#render__svg)
- [render\_\_tbl](#render__tbl)
- [s3\_\_reactivevalues\_all](#s3__reactivevalues_all)
- [ui\_\_breadcrumb](#ui__breadcrumb)
- [ui\_\_footer](#ui__footer)
- [ui\_\_landing\_page](#ui__landing_page)
- [ui\_\_navbar\_\_brand](#ui__navbar__brand)
- [ui\_\_navbar\_\_item\_login](#ui__navbar__item_login)
- [ui\_\_navbar\_\_left](#ui__navbar__left)
- [ui\_\_navbar\_\_menu\_datasets](#ui__navbar__menu_datasets)
- [ui\_\_navbar\_\_menu\_models](#ui__navbar__menu_models)
- [ui\_\_navbar\_\_menu\_settings](#ui__navbar__menu_settings)
- [ui\_\_navbar\_\_menu\_user](#ui__navbar__menu_user)
- [ui\_\_navbar\_\_right](#ui__navbar__right)
- [ui\_\_navbar](#ui__navbar)
- [ui\_\_tab\_\_contact](#ui__tab__contact)
- [ui\_\_tab\_\_datasets\_descriptions](#ui__tab__datasets_descriptions)
- [ui\_\_tab\_\_datasets\_msd](#ui__tab__datasets_msd)
- [ui\_\_tab\_\_datasets\_pca](#ui__tab__datasets_pca)
- [ui\_\_tab\_\_datasets\_predictions](#ui__tab__datasets_predictions)
- [ui\_\_tab\_\_datasets\_survival\_curves](#ui__tab__datasets_survival_curves)
- [ui\_\_tab\_\_datasets\_tsne](#ui__tab__datasets_tsne)
- [ui\_\_tab\_\_datasets\_umap](#ui__tab__datasets_umap)
- [ui\_\_tab\_\_datasets](#ui__tab__datasets)
- [ui\_\_tab\_\_home](#ui__tab__home)
- [ui\_\_tab\_\_login](#ui__tab__login)
- [ui\_\_tab\_\_models\_descriptions](#ui__tab__models_descriptions)
- [ui\_\_tab\_\_models\_fep](#ui__tab__models_fep)
- [ui\_\_tab\_\_models\_non\_redundance\_betas](#ui__tab__models_non_redundance_betas)
- [ui\_\_tab\_\_models\_predictions](#ui__tab__models_predictions)
- [ui\_\_tab\_\_models\_replacement\_factor](#ui__tab__models_replacement_factor)
- [ui\_\_tab\_\_models\_survival\_curves](#ui__tab__models_survival_curves)
- [ui\_\_tab\_\_models](#ui__tab__models)
- [ui\_\_tab\_\_settings\_datasets](#ui__tab__settings_datasets)
- [ui\_\_tab\_\_settings\_models](#ui__tab__settings_models)
- [ui\_\_tab\_\_settings\_papers](#ui__tab__settings_papers)
- [ui\_\_tab\_\_settings\_user](#ui__tab__settings_user)
- [ui\_\_tab\_\_settings](#ui__tab__settings)
- [ui\_\_tab\_\_user\_profile](#ui__tab__user_profile)
- [ui\_\_tab\_\_user\_settings](#ui__tab__user_settings)
- [ui\_\_tab](#ui__tab)
- [ui\_\_tabset](#ui__tabset)
- [util\_\_as\_svg](#util__as_svg)
- [util\_\_cli](#util__cli)
- [util\_\_configure\_bookmarking](#util__configure_bookmarking)
- [util\_\_constants](#util__constants)
- [util\_\_evaljs](#util__evaljs)
- [util\_\_get\_data](#util__get_data)
- [util\_\_get\_help\_file](#util__get_help_file)
- [util\_\_imports](#util__imports)
- [util\_\_in\_devmode](#util__in_devmode)
- [util\_\_init\_penv](#util__init_penv)
- [util\_\_nv2css](#util__nv2css)
- [util\_\_onload](#util__onload)
- [util\_\_opts](#util__opts)
- [util\_\_patch\_pkgload](#util__patch_pkgload)
- [util\_\_patch\_shiny](#util__patch_shiny)
- [util\_\_print\_funcs](#util__print_funcs)
- [util\_\_set\_login\_cookie](#util__set_login_cookie)
- [util\_\_trace\_func\_entry](#util__trace_func_entry)
- [util\_\_trace\_func\_exit](#util__trace_func_exit)
- [util\_\_utils](#util__utils)


## app__app

## app__serve

Currently named `serve_web_app`.

## app__server

## app__ui

## browser__Browser

## cli__cli

## cli__runserver

## cli__visualize

## config__config

## db__DB

## dyn__activate_func_tracing

## dyn__mocks

## hndl__btn__login_auth_spang_lab

## hndl__btn__login_github

## hndl__btn__login_gitlab_spang_lab

## hndl__btn__login_gitlab

## hndl__btn__login_google

## hndl__btn__login

## hndl__btn__logout

## hndl__exit

## hndl__oauth__auth_spang_lab

## hndl__oauth__github

## hndl__oauth__gitlab_spang_lab

## hndl__oauth__gitlab

## hndl__oauth__google

## hndl__oauth

## hndl__sc__auth_completed

## hndl__sc__client_data

## hndl__sc__login_cookie

## hndl__sc__user_id

## html__col

## html__inp

## html__internal_anchor

## html__navbar__anchor

## html__navbar__collapse_button

## html__navbar__header

## html__navbar__item

## html__navbar__left

## html__navbar__menu

## html__navbar__right

## html__navbar__submenu

## html__navbar

## html__row

## html__sidebar_analyze

## html__tab_settings

## html__tab

## html__tabset

## init__const

## init__hndl__bookmark

## init__hndl__btn

## init__hndl__exit

## init__hndl__sc

## init__hndl__su

## init__hndl

## init__outputs

## init__rs__accessible_dataset_ids

## init__rs__accessible_model_ids

## init__rs__dataset

## init__rs__model

## init__rs__prediction

## init__rs__size

## init__rs

## init__rvs

## plot__fep

## plot__msdp

## plot__php

## render__svg

## render__tbl

## s3__reactivevalues_all

## ui__breadcrumb

## ui__footer

## ui__landing_page

## ui__navbar__brand

## ui__navbar__item_login

## ui__navbar__left

## ui__navbar__menu_datasets

## ui__navbar__menu_models

## ui__navbar__menu_settings

## ui__navbar__menu_user

## ui__navbar__right

## ui__navbar

## ui__tab__contact

## ui__tab__datasets_descriptions

## ui__tab__datasets_msd

## ui__tab__datasets_pca

## ui__tab__datasets_predictions

## ui__tab__datasets_survival_curves

## ui__tab__datasets_tsne

## ui__tab__datasets_umap

## ui__tab__datasets

## ui__tab__home

## ui__tab__login

## ui__tab__models_descriptions

## ui__tab__models_fep

## ui__tab__models_non_redundance_betas

## ui__tab__models_predictions

## ui__tab__models_replacement_factor

## ui__tab__models_survival_curves

## ui__tab__models

## ui__tab__settings_datasets

## ui__tab__settings_models

## ui__tab__settings_papers

## ui__tab__settings_user

## ui__tab__settings

## ui__tab__user_profile

## ui__tab__user_settings

## ui__tab

## ui__tabset

## util__as_svg

## util__cli

## util__configure_bookmarking

## util__constants

## util__evaljs

## util__get_data

## util__get_help_file

## util__imports

## util__in_devmode

## util__init_penv

## util__nv2css

## util__onload

## util__opts

## util__patch_pkgload

## util__patch_shiny

## util__print_funcs

## util__set_login_cookie

## util__trace_func_entry

## util__trace_func_exit

## util__utils

