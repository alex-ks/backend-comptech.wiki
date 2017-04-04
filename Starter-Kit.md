# 0. Ликбез

Неопенсорсные лекции по C#:

https://drive.google.com/drive/folders/0B1BQpQ3xKAzISUtmRTJxY09FTjA?usp=sharing

Коротко о HTTP и REST:
https://habrahabr.ru/post/50147/

# 1. Установка .NET Core

Для Windows желательно установить Visual Studio 2015 (Community) и .NET Core SDK. Для Linux - только SDK, редактирование кода - в любом текстовом редакторе (рекомендуется [Visual Studio Code](https://code.visualstudio.com/)).

Установка .NET Core достаточно подробно расписана как для [Windows](https://www.microsoft.com/net/core#windowsvs2015), так и для [Linux](https://www.microsoft.com/net/core#linuxubuntu) на сайте Microsoft.

В инструкции для Linux Ubuntu предлагается скачать пакет `dotnet-dev-1.0.0-preview2.1-003177`, но нам нужен пакет `dotnet-dev-1.0.0-preview2-003131`. Все остальные шаги не меняются. Как поставить .NET Core 1.0.1 для Debian - пока открытый вопрос.

# 2. Установка REST-клиента

Для тестирования сервиса пригодится приложение, способное отправлять HTTP-запросы. Для Chrome есть приложение [Postman](https://chrome.google.com/webstore/detail/postman/fhbjgbiflinjbdggehcddcbncdddomop), для Firefox - расширение [HttpRequester](https://addons.mozilla.org/ru/firefox/addon/httprequester/), но можно пользоваться любым инструментом.

# 3. Сборка и запуск sample

## Сборка и запуск из командной строки

```bash
cd <repo root>/Asp.Net.Sample  # go to solution directory
dotnet restore                 # restore solution dependencies
cd src/Asp.Net.Sample          # go to project directory
dotnet run                     # build and run sample
```

## Сборка и запуск в Visual Studio

При открытии решения в Visual Studio восстановление зависимостей будет произведено автоматически.
Для сборки проекта используйте `Ctrl+Shift+B`.

Для запуска есть две опции: с помощью IIS Express (встроен в Visual Studio) в качестве сервера, и непосредственно сам сервис (приложения ASP.NET Core являются self-hosted и содержат в себе сервер Kestrel).

# 4. Структура Sample

[Комментарии будут добавлены позже]
- src
   - Asp.Net.Sample
      - Controllers
         - UsersController.cs
      - Data
         - ApplicationDbContext.cs
         - ApplicationRole.cs
         - ApplicationUser.cs
      - Migrations
      - Models
         - RegisterRequest.cs
      - Properties
         - launchSettings.json
      - appsettings.json
      - nuget.config
      - Program.cs
      - project.json
      - ServiceResources.resx
      - Startup.cs
      - web.config
      - Asp.Net.Sample.xproj
- global.json
- Asp.Net.Sample.sln

# 5. Ссылки по ASP.NET Core

[Building your first ASP.NET Core MVC app with Visual Studio](https://docs.microsoft.com/en-us/aspnet/core/tutorials/first-mvc-app/)

[Handling requests with controllers in ASP.NET MVC Core](https://docs.microsoft.com/en-us/aspnet/core/mvc/controllers/actions)

[Dependency injection into controllers](https://docs.microsoft.com/en-us/aspnet/core/mvc/controllers/dependency-injection)

[ASP.NET Core class reference](https://docs.microsoft.com/en-us/aspnet/core/api/)