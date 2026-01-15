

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Вставки видов, фрагментов, OLE объектов ](bb2331024.md) > [Интерфейс IInsertionDefinition ](iinsertiondefinition.md) > [IInsertionDefinition - методы ](iinsertiondefinition_methods.md) Open - Открыть документ-источник на редактирование | Scroll [ [ [ ](iinsertionparameters.md "К следующему разделу")](iinsertiondefinition_methods.md "На уровень выше")](iinsertiondefinition_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс..](iinsertiondefinition.md)

Синтаксис Automation:

LPDISPATCH Open( BOOL Visible,

BOOL ReadOnly );

Синтаксис COM:

HRESULT Open( BOOL Visible,

BOOL ReadOnly,

IKompasDocument2D ** Result );

Выходные параметры:

| Visible | \- открыть в видимом режиме (по умолчанию - TRUE), |
| --- | --- |
| ReadOnly | \- открыть только для чтения (по умолчанию - FALSE). |
  
Возвращаемое значение:

|  | \- указатель на интерфейс документа [IKompasDocument2D](ikompasdocument2d.md). |
| --- | --- |
  
Примечание:

Метод позволяет открыть документ-источник на редактирование.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |