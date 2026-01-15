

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Макрообъекты ](bb2346750.md) > [Интерфейс IAnnotativeContainer ](iannotativecontainer.md) > [IAnnotativeContainer - методы ](iannotativecontainer_methods.md) CreateByGeomObject - Преобразовать геометрический объект в аннотационный | Scroll [ [ [ ](iannotativeobject.md "К следующему разделу")](iannotativecontainer_methods.md "На уровень выше")](iannotativecontainer_addobjects.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iannotativecontainer.md)

Синтаксис Automation:

LPDISPATCH CreateByGeomObject( LPDISPATCH obj );

Синтаксис COM:

HRESULT CreateByGeomObject( IDrawingObject * obj,

IAnnotativeObject ** Result );

Входные параметры:

| obj | \- указатель на интерфейс геометрического объекта [IDrawingObject](idrawingobject.md). |
| --- | --- |
  
Возвращаемое значение:

|  | \- указатель на интерфейс аннотационного объекта [IAnnotativeObject](iannotativeobject.md). |
| --- | --- |
  
Примечание:

Метод позволяет преобразовать геометрический объект в аннотационный и добавить его в контейнер.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |