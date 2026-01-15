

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Операции, массивы, эскизы, точки ](bc2278808.md) > [Точки ](bc2284065.md) > [Интерфейс IPoint3D ](ipoint3d.md) > [IPoint3D - методы ](ipoint3d_methods.md) SetAssociationObject - Установить опорный объект | Scroll [ [ [ ](bc2284488.md "К следующему разделу")](ipoint3d_methods.md "На уровень выше")](ipoint3d_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ipoint3d.md)

Синтаксис Automation:

BOOL SetAssociationObject( LPDISPATCH obj );

Синтаксис COM:

HRESULT SetAssociationObject([in] IModelObject* obj, [out, retval] VARIANT_BOOL * Result );

Входные параметры:

| obj | \- указатель на опорный объект. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

Метод позволяет установить опорный объект только для типа точки по координатам ([IPoint3D::ParameterType](ipoint3d_parametertype.md)).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |