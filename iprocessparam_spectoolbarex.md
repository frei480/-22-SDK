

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Параметры процесса ](ap1803662.md) > [Интерфейс IProcessParam ](iprocessparam.md) > [IProcessParam - свойства ](iprocessparam_props.md) SpecToolbarEx - Специальная панель | Scroll [ [ [ ](iprocessparam_methods.md "К следующему разделу")](iprocessparam_props.md "На уровень выше")](iprocessparam_spectoolbar.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iprocessparam.md)

Тип данных long.

Синтаксис Automation:

| SpecToolbarEx = iObject.SpecToolbarEx | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.SpecToolbarEx = SpecToolbarEx | Установить свойство ([* ](1.md)) |
| SpecToolbarEx = iObject.GetSpecToolbarEx() | Получить свойство([**](2.md)) |
| iObject.SetSpecToolbarEx(SpecToolbarEx) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_SpecToolbarEx(&SpecToolbarEx) | Получить свойство |
| --- | --- |
| iObject->put_SpecToolbarEx(SpecToolbarEx) | Установить свойство |
  
Значение свойства:

long идентификатор спецпанели в Панели свойств.

Примечание:

Данное свойство является расширением свойства [SpecToolbar](iprocessparam_spectoolbar.md).

Свойство позволяет установить или получить идентификатор спецпанели. Может быть установлен идентификатор из перечисления [SpecPropertyToolBarEnum](specpropertytoolbarenum.md) \- Предопределенные спецпанели для панели свойств либо задан идентификатор ресурса пользовательской спецпанели, уникальный в рамках библиотеки.

Свойство SpecToolbarEx используется совместно со свойствами [ResModule](iprocessparam_resmodule.md) и [BmpBeginId](iprocessparam_bmpbeginid.md).

Чтобы описать пользовательскую спецпанель, нужно:

1\. Объявить уникальный идентификатор спецпанели в h файле

#define ITB_SPEC_TOOLBAR 3000

#define END_OF_RESOURCE_TABLE 0xffff

2\. В ресурсном файле описать RCDATA панели и пользовательские кнопки

rc2-файл:

ITB_SPEC_TOOLBAR RCDATA

{

1 //pbEnter

2 //pbEsc

3 //pbHelpсправка

20 //пользовательская кнопка

END_OF_RESOURCE_TABLE

}

В примере для пользовательской спецпанели определено 4 кнопки.

1, 2, 3 - предопределенные кнопки из перечисления [SpecPropertyToolBarEnum](specpropertytoolbarenum.md)

20 - пользовательская кнопка

//битмап для пользовательской кнопки спецпанели

20 BITMAP "res\\\st_reduc.bmp" // CREATE процесса настройки фильтра для выбора объектов отчета

//tips\hint для пользовательской кнопки спецпанели

STRINGTABLE LOADONCALL MOVEABLE DISCARDABLE

BEGIN

20 "Для тестирования пользовательской кнопки\nПользовательская кнопка"

END

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |