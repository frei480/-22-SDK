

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


| [Создание прикладных библиотек ](libraries_create.md) > [Оформление прикладных библиотек типа ActiveX ](cr119224.md) > [Интерфейс IKompasLibrary ](ikompaslibrary.md) > [IKompasLibrary - свойства ](ikompaslibrary_props.md) IsFunctionEnable - Признак поддержки приложением функций | Scroll [ [ [ ](ikompaslibrary_isonapplication7.md "К следующему разделу")](ikompaslibrary_props.md "На уровень выше")](ikompaslibrary_displaylibraryname.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ikompaslibrary.md)

Тип данных: BOOL

Синтаксис:

HRESULT IsFunctionEnable( ksKompasLibraryFunctionEnum FunctionID, VARIANT_BOOL * Result );

Входные параметры:

| FunctionID | \- Идентификатор функции из перечисления [ksKompasLibraryFunctionEnum](kskompaslibraryfunctionenum.md). |
| --- | --- |
  
Примечание:

Приложение должно подтвердить, что оно поддерживает нужные ему функции.

Если приложение для какой то функции вернет FALSE. то данная функция вызываться не будет.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |