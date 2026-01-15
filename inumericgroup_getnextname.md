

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Автонумерация и сортировка объектов ](bb3107129.md) > [Интерфейс INumericGroup ](inumericgroup.md) > [INumericGroup - методы ](inumericgroup_methods.md) GetNextName - Получить имя следующего объекта в группе | Scroll [ [ [ ](inumericgroup_getobjectnumber.md "К следующему разделу")](inumericgroup_methods.md "На уровень выше")](inumericgroup_isenableadd.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](inumericgroup.md)

Синтаксис Automation:

BSTR GetNextName( LPDISPATCH Object );

Синтаксис COM:

HRESULT GetNextName( IKompasAPIObject * Object, BSTR * Result );

Возвращаемое значение:

|  | \- Имя следующего объекта в группе. |
| --- | --- |
  
Входные параметры:

| Object | \- указатель на интерфейс объекта [IKompasAPIObject](ikompasapiobject.md), |
| --- | --- |
  
Примечание:

Метод используется для предварительного получения имени объекта перед добавлением в группу нумерации.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |