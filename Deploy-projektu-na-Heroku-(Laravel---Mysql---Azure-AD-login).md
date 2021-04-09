## 1. Vytvoření aplikace s libovolným názvem (já si zvolil semestralni-prace-4iz278)

## 2. Nastavení automatického deploymentu z Githubu

- v záložce **Deploy** zvolit Github kliknout na connect u konkrétního repozitáře
![Github deploy](https://imgur.com/kVDewIs.png)

- doporučuji zapnout automatický deployment
![Automatic deployment](https://imgur.com/G87AXp6.png)

- první deploy je potřeba udělat ručně
![Manual deploy](https://imgur.com/JIgiZ5j.png)

## 3. Konfigurace aplikace pro Laravel prostředí
- aplikace na adrese _jmeno-aplikace_.herokuapp.com by ale měla vracet **Forbidden**, protože není nastavené nasměrování do složky`/public`,
  to se dá snadno opravit přes Procfile, pomocí kterého se aplikace spouští v rámci heroku dyna:

```bash
# Procfile v root adresáři
web: vendor/bin/heroku-php-apache2 public/
```

- po nastavení procfile se aplikace spustí, ale vyhodí error HTTP 500, protože jí chybí konfigurace databáze a aplikačního klíče
ty se dají nastavit přes Heroku web...

- aplikační klíč je možné vygenerovat přímo přes artisan script
```bash
php artisan key:generate --show
```

- nastavení environment proměnných se dá snadno v záložce **Settings** po rozkliknutí **Reveal config vars**
![Config vars](https://imgur.com/IX7rt3n.png)
![APP_KEY](https://imgur.com/ZxnZ6jn.png)

## 4. Nastavení databáze a jiných externích služeb

- pro přidání databázového serveru je potřeba nainstalovat addon ClearDB (je možné použít i jiné) a následně vybrat free plán

![Clear DB](https://imgur.com/yA8dTbU.png)
![Clear DB Free plan](https://imgur.com/hHz6vI8.png)

- po přidání doplňku se automaticky vytvoří proměnná `CLEARDB_DATABASE_URL`. 
![Clear DB database url](https://imgur.com/muw5Bso.png)

- Laravel ale očekává proměnnou `DATABASE_URL` a tak je potřeba ji zkopírovat do nové proměnné s názvem `DATABASE_URL` (proměnná se nedá přejmenovat, protože je spravovaná doplňkem)

![DATABASE URL](https://imgur.com/aFsGCgE.png)

## 5. Spuštění databázových migrací

- pro spuštění migrací stačí pouze spustit konzoli:

![Heroku console](https://imgur.com/wdKIA0m.png)

a spustit příkaz `php artisan migrate` a potvrdit spuštění v produkci

![Migrate](https://imgur.com/nGlRcSY.png)
![Production vibe check](https://imgur.com/xUpoTFx.png)

Pokud při migraci dojde k chybě MySQL, je potřeba upravit aplikační service provider viz [https://laravel-news.com/laravel-5-4-key-too-long-error](https://laravel-news.com/laravel-5-4-key-too-long-error) a následně spustit příkaz `php artisan migrate:fresh`.

![Mysql shit](https://imgur.com/KegTxpb.png)

## 6. That's all folks