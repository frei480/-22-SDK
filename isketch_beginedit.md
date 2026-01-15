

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Операции, массивы, эскизы, точки ](bc2278808.md) > [Эскиз ](bc2287727.md) > [Интерфейс ISketch ](isketch.md) > [ISketch - методы ](isketch_methods.md) BeginEdit - Войти в режим редактирования эскиза | Scroll [ [ [ ](isketch_begineditex.md "К следующему разделу")](isketch_methods.md "На уровень выше")](isketch_addsketch.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](isketch.md)

Синтаксис Automation:

BeginEdit();

Возвращаемое значение:

| SketchDoc | \- указатель на интерфейс [IFragmentDocument](ifragmentdocument.md). |
| --- | --- |
  
Синтаксис COM:

HRESULT BeginEdit( [out, retval] IFragmentDocument ** SketchDoc );

Возвращаемое значение:

| SketchDoc | \- указатель на интерфейс [IFragmentDocument](ifragmentdocument.md). |
| --- | --- |
  
Примечание:

После редактирования необходимо вызвать функцию [ISketch::EndEdit](isketch_endedit.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |