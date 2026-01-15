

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Базовые интерфейсы ](ba1711015.md) > [Интерфейс IKompasDocument2D1 ](ikompasdocument2d1.md) > [IKompasDocument2D1 - методы ](ikompasdocument2d1_methods.md) IsVariableNameValid - Проверить допустимость создания новой переменной с данным именем | Scroll [ [ [ ](ikompasdocument2d1_rebuilddocument.md "К следующему разделу")](ikompasdocument2d1_methods.md "На уровень выше")](ikompasdocument2d1_selectobjects.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ikompasdocument2d1.md)

Синтаксис Automation:

BOOL IsVariableNameValid( BSTR Name );

Синтаксис COM:

HRESULT IsVariableNameValid( BSTR Name, BOOL * Result );

Входные параметры:

| Name | \- имя переменной. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- переменную с данным именем создать можно, |
| --- | --- |
| FALSE | \- переменную с данным именем создать нельзя. |
  
Метод позволяет проверить, можно ли создать переменную с данным именем (проверяются синтаксис имени и наличие в документе переменной с данным именем).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |