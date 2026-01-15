

## Please enable JavaScript to view this site.

# Справочная система SDK КОМПАС-3D

  * [Поделиться](javascript:hmWebHelp.closeTopNav\(\); "Share this Topic")
  * [Сайт АСКОН](https://ascon.ru/ "Сайт АСКОН")
  * КОМПАС-3D
    * [Видео](https://kompas.ru/publications/video "Видео")
    * [Статьи](https://kompas.ru/publications/articles/ "Статьи")
  * Ресурсы
    * [Форум](https://forum.ascon.ru/ "Форум пользователей")
    * [Поддержка](https://support.ascon.ru/request/ "Служба поддержки")
    * [ВКонтакте](https://vk.com/kompas_home "КОМПАС-3D ВКонтакте")
  * 


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Менеджер лицензий ](ap1981077.md) > [Интерфейс IApplicationLicenseManager ](iapplicationlicensemanager.md) > [IApplicationLicenseManager - методы ](iapplicationlicensemanager_methods.md) RegisterLibraryNumber - Зарегистрировать номер продукта на сервере лицензий Компас | Scroll [ [ [ ](iapplicationlicensemanager_unregisterlibrarynumber.md "К следующему разделу")](iapplicationlicensemanager_methods.md "На уровень выше")](iapplicationlicensemanager_enablekompasinvisible.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iapplicationlicensemanager.md)

Синтаксис Automation:

long RegisterLibraryNumber( long ProductNumber );

Синтаксис COM:

HRESULT RegisterLibraryNumber( long ProductNumber, long * ProductNumbUnicueId );

Возвращаемое значение:

|  | Уникальный идентификатор продукта. |
| --- | --- |
  
Входные параметры:

| long ProductNumber | \- номер продукта. |
| --- | --- |
  
Примечание

Уникальный идентификатор продукта используется для разрегистрации продукта функцией [IApplicationLicenseManager::UnRegisterLibraryNumber](iapplicationlicensemanager_unregisterlibrarynumber.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |