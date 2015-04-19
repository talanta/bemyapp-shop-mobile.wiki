[Stack](#Stack)
[Archi](#Archi)
[Distribution](#Distribution)

###Stack
- Dagger
- ButterKnife
- OttoBus
- Retrofit
- RxJava
- Fresco
- MaterialLib
- MaterialDrawer  

###Archi: MVP
- UI
 - Activity
	 - [ ] BaseActivity
	  - [ ] LandingActivity
	  - [ ] SearchActivity
	  - [ ] DetailsActivity
  - Fragment
	  - [ ] BaseFragment
	  - [ ] SearchFragment
	  - [ ] WishListFragment
  - Adapter
	  - [ ] LandingScreensAdapter
	  - [ ] SearchAutocompleteAdapter
	  - [ ] ItemsAdapter
	  - [ ] ResultItemsAdapter
- Presenter
	- [ ] LandingPresenter
	- [ ] SearchPresenter
	- [ ] DetailsPresenter
- DI
	- [ ] Application
	- Modules
		- [ ] RootModule
		- [ ] PresenterModule
		- [ ] ActivityModule
		- [ ] RepositoryModule
- Repository
	- Model
		- SearchRequest
	- ShopApi
	- Settings  

###Distribution & analytics

- Beta
- Crashlytics