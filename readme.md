## sommaire

- [Services](#services)
- [prerequisite](#prerequisite)
    - [make](#make)
    - [Php extension](#php-extension)
- [Installation & Configuration du projet](#installation--configuration-du-projet)
    - [Installation le projet](#installation-le-projet)
    - [installer le vendor](#installer-le-vendor)
    - [Lancer les api avec maker](#lancer-les-api-avec-maker)
    - [Lancer les api sans maker](#lancer-les-api-sans-maker)
- [MPD](#mpd)
- [Creation d'une api laravel](#creation-dune-api-laravel)
    - [Création d'un projet laravel](#création-dun-projet-laravel)
    - [Création d'une route laravel](#création-dune-route-laravel)
    - [Creation d'une migration / model / controller laravel](#creation-dune-migration--model--controller-laravel)
    - [Créer la migration](#créer-la-migration)
    - [Remplir le model, exemple ci-dessous](#remplir-le-model-exemple-ci-dessous)
    - [Remplir les méthodes du controller, exemple ci-dessous](#remplir-les-méthodes-du-controller-exemple-ci-dessous)
- [Mise en place d'un token JWT](#mise-en-place-dun-token-jwt)
    - [installer le package](#installer-le-package)
    - [completer le model](#completer-le-model)
    - [Login Controller](#login-controller)
    - [Récupérer le token](#récupérer-le-token)
- [Configuration d'un docker-compose](#configuration-du-docker-compose)
- [Ajout d'un sous module](#ajout-dun-sous-module)
- [Pin](#pin)
- [License](#license)

***

## prerequisite

- [docker](https://docs.docker.com/desktop/setup/install/windows-install/)
- [php 8.3](https://www.php.net/downloads.php)
- [wsl2](https://learn.microsoft.com/fr-fr/windows/wsl/install)
- [make](https://www.gnu.org/software/make/)
- [composer](https://getcomposer.org/download/)
- [nodejs](https://nodejs.org/en/download/)
- [postman](https://www.postman.com/downloads/)

### make

#### windows

installer [chocolatey](https://chocolatey.org/install) puis

```bash
choco install make
```

#### linux

```bash
sudo apt install make
```

#### mac

```bash
brew install make
```

### Php extension

#### windows

```ini
extension = pgsql
extension = pdo_pgsql
extension = fileinfo
extension = curl
```

## Installation & Configuration du projet

### Installation le projet

```bash
git clone https://gitlab.com/ydays3993040/greeny/greeny-dev.git
```

Se mettre sur la branche next

```bash
 git checkout next
```

Charger les sous-modules

```bash
make init-all
```

### installer le vendor

```bash
  make composer-install
```

### Lancer les api avec maker

Pour lancer les api

```bash
make up-all
```

Pour stopper les api

```bash
make down-all
```

Pour toute autre commande

```bash
make help
```

### Lancer les api sans maker

Se placer dans le dossier de l'api à lancer et lancer la commande suivante

```bash
php artisan serve
```

## MPD

![MPD](./mpd.svg)

***

## Creation d'une api laravel

### Création d'un projet laravel

```bash
composer create-project laravel/laravel nomDeAPI
```

### Création d'une route laravel

```bash
Crée un fichier nomDeAPI dans la route avec 
```php
<?php

use Illuminate\Support\Facades\Route;
use App\Http\Controllers\UserController;

/**
 * v1.0.0
 */

Route::group(['prefix' => 'exemple'], function () {
    Route::get('/hello', [UserController::class, 'index']);
});
```

Puis mettre ce code dans api.php

```
require __DIR__.'/user.php';
```

### Creation d'une migration / model / controller laravel

```bash
php artisan make:model Model -mcr 
```

Pourquoi -mcr ?

- migration

- controller

- resource (permet d'implémenter le CRUD directement dans le controller)

#### Remplir la migration, exemple ci-dessous

```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    /**
     * Run the migrations.
     */
    public function up(): void
    {
        Schema::create('settings', function (Blueprint $table) {
            $table->id();
            $table->integer('theme');
            $table->string('language');
            $table->timestamps();
        });
    }

    /**
     * Reverse the migrations.
     */
    public function down(): void
    {
        Schema::dropIfExists('settings');
    }
};
```

### Créer la migration

```php
php artisan migrate
``` 

#### On peut préciser une migration spécifique en mentionnant le chemin avec par exemple :

```php
php artisan migrate --path=database/migrations/2024_10_25_071802_create_histories_table.php
```

#### Nous pouvons rajouter des choses à une migration déjà migrate, il faut pour cela faire une nouvelle migration et précisant laquelle nous voulons append puis la migrer, exemple ci-dessous :

```php
php artisan make:migration add_is_reserved_to_posts_table --table=posts
php artisan migrate
```

#### Remplir le model, exemple ci-dessous

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Relations\BelongsTo;
use Illuminate\Database\Eloquent\Relations\HasMany;
use Illuminate\Database\Eloquent\Relations\HasOne;
use Illuminate\Foundation\Auth\User as Authenticatable;
use Illuminate\Notifications\Notifiable;
use Laravel\Sanctum\HasApiTokens;

class User extends Authenticatable
{
    use HasApiTokens, HasFactory, Notifiable;

    /**
     * The attributes that are mass assignable.
     *
     * @var array<string>
     */
    protected $fillable = [
        'picture',
        'nickname',
        'first_name',
        'last_name',
        'location',
        'email',
        'birth_year',
        'delete_at',
        'id_setting',
        'id_statistic',
        'id_authentication',
    ];

    /**
     * The attributes that should be hidden for serialization.
     *
     * @var array<int, string>
     */
    protected $hidden = [
        'remember_token',
    ];

    /***
     * Relation One to One
     * 
     * @params None
     * @return HasOne
     */
    public function setting(): HasOne
    {
        return $this->hasOne(Setting::class, 'id', 'id_setting');
    }

    public function statistic(): HasOne
    {
        return $this->hasOne(Statistic::class, 'id', 'id_statistic');

    }

    public function authentication(): HasOne
    {
        return $this->hasOne(Authentication::class, 'id', 'id_authentication');
    }

    /***
     * Relation One to Many
     * 
     * @params None
     * @return HasMany
     */
    public function follows(): HasMany
    {
        return $this->hasMany(Follow::class);
    }

    public function reviews(): HasMany
    {
        return $this->hasMany(Review::class);
    }

    /***
     * Relation Many to One
     * 
     * @params None
     * @return BelongsTo
     */

    public function history(): BelongsTo
    {
        return $this->belongsTo(History::class);
    }

    public function like(): BelongsTo
    {
        return $this->belongsTo(Like::class);
    }

    public function notification(): BelongsTo
    {
        return $this->belongsTo(Notification::class);
    }
}
```

#### Remplir les méthodes du controller, exemple ci-dessous

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;

class ProductController extends Controller
{
    /**
     * Display a listing of the resource.
     */
    public function index()
    {
        // Code pour afficher la liste des ressources (produits)        
        return "Hello World !";
    }

    /**
     * Show the form for creating a new resource.
     */
    public function create()
    {
        // Code pour afficher le formulaire de création d'une nouvelle ressource
    }

    /**
     * Store a newly created resource in storage.
     */
    public function store(Request $request)
    {
        // Code pour enregistrer une nouvelle ressource dans la base de données
    }

    /**
     * Display the specified resource.
     */
    public function show($id)
    {
        // Code pour afficher une ressource spécifique
    }

    /**
     * Show the form for editing the specified resource.
     */
    public function edit($id)
    {
        // Code pour afficher le formulaire d'édition d'une ressource spécifique
    }

    /**
     * Update the specified resource in storage.
     */
    public function update(Request $request, $id)
    {
        // Code pour mettre à jour une ressource spécifique dans la base de données
    }

    /**
     * Remove the specified resource from storage.
     */
    public function destroy($id)
    {
        // Code pour supprimer une ressource spécifique de la base de données
    }
}
```

## Mise en place d'un token JWT

### installer le package

```bash
composer require tymon/jwt-auth
```

Puis publier le package

```bash
php artisan vendor:publish --provider="Tymon\JWTAuth\Providers\LaravelServiceProvider"
```

Générer la clé secrète dans le fichier .env

```bash
php artisan jwt:secret
```

Config le guard, dans le fichier config/auth.php, remplacer le sanctum par jwt

```php
'guards' => [
    'api' => [
        'driver' => 'jwt',
        'provider' => 'users',
    ],
],
```

### completer le model

```php
    
use Tymon\JWTAuth\Contracts\JWTSubject;
use Tymon\JWTAuth\JWTSubject;

class User extends Authenticatable implements JWTSubject
{
    use HasApiTokens, HasFactory, Notifiable;

    // ...

    /**
     * Get the identifier that will be stored in the subject claim of the JWT.
     *
     * @return mixed
     */
    public function getJWTIdentifier()
    {
        return $this->getKey();
    }

    /**
     * Return a key value array, containing any custom claims to be added to the JWT.
     *
     * @return array
     */
    public function getJWTCustomClaims()
    {
        return [];
    }
}
```

### Login Controller

```php
    
use Illuminate\Http\Request;    
use App\Models\User;
use Tymon\JWTAuth\Facades\JWTAuth;
use Tymon\JWTAuth\Exceptions\JWTException;
use Illuminate\Support\Facades\Auth;
use Illuminate\Support\Facades\Validator;
use Illuminate\Validation\ValidationException;
use Illuminate\Http\JsonResponse;
use Illuminate\Http\Response;
use App\Http\Controllers\Controller;
use Illuminate\Support\Facades\Hash;
use Illuminate\Support\Str;
use Illuminate\Support\Facades\DB;

class AuthController extends Controller
{
    public function login(Request $request): JsonResponse
    {
        $credentials = $request->only('email', 'password');

        try {
            if (!$token = JWTAuth::attempt($credentials)) {
                return response()->json(['error' => 'Unauthorized'], 401);
            }
        } catch (JWTException $e) {
            return response()->json(['error' => 'Could not create token'], 500);
        }

        return response()->json(compact('token'));
    }
}
```

## Récupérer le token

```php
 /**
     * Display information user connected with token jwt
     */
    public function me(): JsonResponse
    {
        try {
            // vérifie si le token est présent
            $token= request()->bearerToken();
            if (! $token) {
                return response()->json([
                    'message' => 'Bad request!',
                ], 400);
            }

            // decrypt le token JWT, sub = id de l'utilisateur
            $payload = auth()->setToken($token)->getPayload();
            $userId = $payload->get('sub');

            // récupère l'utilisateur avec le token
            $user = User::with('location')->find($userId);


            return response()->json([
                'message' => 'Token',
                'token' => $user,
            ], 200);
        } catch (Exception $e) {
            return response()->json([
                'message' => 'Erreur : '.$e->getMessage(),
            ], 500);
        }
    }
```

Accéder a la route avec http://127.0.0.1:8000/api/exemple/hello

## Configuration du docker-compose

```yaml
  api-exemple: # nom du service
    build: # lien le dockerfile
      context: ./api-exemple
      dockerfile: Dockerfile
    container_name: api-exemple       # nom du container
    ports:
      - "8001:8000"                   # port du container
    volumes:
      - ./api-exemple:/var/www/html   # chemin du volume
    networks:
      - greeny                        # nom du network
```

## Ajout d'un sous module

```bash
git submodule add https://github.com/Thomas-Zabalo/Lagitech_back.git back/api-laravel
git submodule add https://github.com/Thomas-Zabalo/Lagitech_front.git back/api-laravel
```
## Pin

```
./vendor/bin/pint
```

***

## License

Greeny - 2024-2025
