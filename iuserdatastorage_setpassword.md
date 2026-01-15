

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Хранилища ](ba1953503.md) > [Интерфейс IUserDataStorage ](iuserdatastorage.md) > [IUserDataStorage - методы ](iuserdatastorage_methods.md) SetPassword - Установить пароль на изменение данных в хранилище | Scroll [ [ [ ](iuserdatastorages.md "К следующему разделу")](iuserdatastorage_methods.md "На уровень выше")](iuserdatastorage_setobject.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iuserdatastorage.md)

Синтаксис Automation:

BOOL SetPassword( LPCTSTR oldPass, LPCTSTR newPass );

Синтаксис COM:

HRESULT SetPassword( [in] BSTR OldPass,

[in] BSTR NewPass,

[out, retval] VARIANT_BOOL* Result);

Входные параметры:

| OldPass | \- старый пароль, |
| --- | --- |
| NewPass | \- новый пароль. |
  
Примечание:

1\. Если хранилище защищено паролем от изменений, то изменить пароль можно, только указав текущий пароль.

2\. По умолчанию пароль представляет собой пустую строку или нулевой указатель.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |