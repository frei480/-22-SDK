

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Автонумерация и сортировка объектов ](bb3107129.md) > [Интерфейс INumericGroup ](inumericgroup.md) > [INumericGroup - методы ](inumericgroup_methods.md) GetObjectNumber - Строковый номер объекта в группе | Scroll [ [ [ ](iautosortobjectsparameters.md "К следующему разделу")](inumericgroup_methods.md "На уровень выше")](inumericgroup_getnextname.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](inumericgroup.md)

Синтаксис Automation:

BSTR GetObjectNumber( LPDISPATCH Object, BOOL FullName );

Синтаксис COM:

HRESULT GetObjectNumber( IKompasAPIObject * Object, BOOL FullName, BSTR * Result );

Возвращаемое значение:

|  | \- Строковый номер объекта в группе. |
| --- | --- |
  
Входные параметры:

| Object | \- указатель на интерфейс объекта [IKompasAPIObject](ikompasapiobject.md), |
| --- | --- |
| FullName | \- TRUE - вернуть полное имя, FALSE - только номер. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |