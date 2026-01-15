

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Вспомогательные объекты, 3D-кривые и элементы тела ](bc1711351.md) > [3D-кривые и элементы тела ](bc2014000.md) > [Интерфейс IModelObjects ](imodelobjects.md) > [IModelObjects - свойства ](imodelobjects_props.md) > [Интерфейс IArc3D ](iarc3d.md) > [IArc3D - свойства ](iarc3d_props.md) Point3DParameters - Получить интерфейс параметров точки | Scroll [ [ [ ](iarc3d_radius.md "К следующему разделу")](iarc3d_props.md "На уровень выше")](iarc3d_point3dparameterstype.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iarc3d.md)

Тип данных: указатель на интерфейс [IKompasAPIObject](ikompasapiobject.md)

Синтаксис Automation:

| Point3DParameters = Object.Point3DParameters( Index ) | Получить свойство ([* ](1.md)) |
| --- | --- |
| Point3DParameters = Object.GetPoint3DParameters( Index ) | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_Point3DParameters( Index, &Point3DParameters ) | Получить свойство |
| --- | --- |
  
Входные параметры:

Index - индекс вершины из перечисления [ksArc3DParameterEnum](ksarc3dparameterenum.md).

Свойство позволяет задать вершину дуги, используя способы построения точки.

Примечание

Свойство доступно только для чтения.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |