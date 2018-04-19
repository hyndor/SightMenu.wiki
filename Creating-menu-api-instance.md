# Menu Api

Menu Api class has a singe static method to create Menu Api Instance that belongs to your JavaPlugin. You should create only one menu api instance per java plugin. Usually you will call this method in your onEnable method.

```
    private MenuApiInstance apiInstance;
  
    @Override
    public void onEnable() {
        apiInstance = MenuApi.prepare(this);
    }

    public MenuApiInstance getMenuApi() {
        return apiInstance;
    }

```

MenuApiInstance contains basic methods for creating templates and sessions, also for menu tracking. In next wiki pages I will expect that you have already created it, and will just use 'apiInstance'

