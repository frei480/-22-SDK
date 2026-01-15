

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Операции, массивы, эскизы, точки ](bc2278808.md) > [Операции ](bc2279073.md) > [Интерфейс IExtrusions ](iextrusions.md) > [IExtrusions - методы ](iextrusions_methods.md) Add - Создать операцию выдавливание | Scroll [ [ [ ](irotateds.md "К следующему разделу")](iextrusions_methods.md "На уровень выше")](iextrusions_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iextrusions.md)

Синтаксис Automation:

LPDISPATH Add(ksObj3dTypeEnum ExtrusionType);

Синтаксис COM:

HRESULT Add( ksObj3dTypeEnum ExtrusionType, IExtrusion ** Result);

Возвращаемое значение:

| Указатель на интерфейс операции выдавливание [IExtrusion](iextrusion.md) | \- в случае удачного завершения. |
| --- | --- |
  
Примечания:

1\. Метод позволяет создать новый интерфейс операции выдавливания.

2\. Допустимыми значениями ExtrusionType являются o3d_bossExtrusion, o3d_cutExtrusion.

3\. После получения нового интерфейса нужно задать параметры операции выдавливание и вызвать метод [IModelObject::Update](imodelobject_update.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |