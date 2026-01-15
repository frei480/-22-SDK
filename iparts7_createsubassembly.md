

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Компоненты ](bc2609111.md) > [Интерфейс IParts7 ](iparts7.md) > [IParts7 - методы ](iparts7_methods.md) CreateSubAssembly - Объединить в подсборку | Scroll [ [ [ ](iparts7_findpart.md "К следующему разделу")](iparts7_methods.md "На уровень выше")](iparts7_createdocumentex.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iparts7.md)

Синтаксис Automation :

LPDISPATCH CreateSubAssembly( VARIANT Parts, BSTR FileName );

Синтаксис COM :

HRESULT CreateSubAssembly( VARIANT Parts, BSTR FileName, IPart7 * * Result );

Возвращаемое значение:

|  | \- Указатель на интерфейс новой вставки [IPart7](ipart7.md), |
| --- | --- |
  
Входные параметры:

| Parts | \- Список SafeArray VT_ARRAY | VT_DISPATCH перемещаемых в подсборку вставок [IPart7](ipart7.md), |
| --- | --- |
| FileName | \- Имя файла. |
  
Версия: Компас v20

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |