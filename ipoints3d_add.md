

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Операции, массивы, эскизы, точки ](bc2278808.md) > [Точки ](bc2284065.md) > [Интерфейс IPoints3D ](ipoints3d.md) > [IPoints3D - методы ](ipoints3d_methods.md) Add - Создать новый элемент и добавить его в коллекцию | Scroll [ [ [ ](ipoint3d.md "К следующему разделу")](ipoints3d_methods.md "На уровень выше")](ipoints3d_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ipoints3d.md)

Синтаксис Automation:

LPDISPATCH Add;

Синтаксис COM:

HRESULT Add( IPoint3D** Result);

Возвращаемое значение:

|  | Указатель на интерфейс пространственной точки [IPoint3D](ipoint3d.md). |
| --- | --- |
  
Примечание:

Метод позволяет создать новый интерфейс пространственной точки. После получения нового интерфейса нужно задать параметры элемента и вызвать метод [IModelObject::Update](imodelobject_update.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |