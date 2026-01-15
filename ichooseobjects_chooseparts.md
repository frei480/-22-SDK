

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Компоненты ](bc2609111.md) > [Интерфейс IChooseObjects ](ichooseobjects.md) > [IChooseObjects - свойства ](ichooseobjects_propers.md) ChooseParts - Массив вставок (SAFEARRAY) | Scroll [ [ [ ](ichooseobjects_choosepartstype.md "К следующему разделу")](ichooseobjects_propers.md "На уровень выше")](ichooseobjects_choosebodies.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ichooseobjects.md)

Тип данных: VARIANT

Синтаксис Automation:

| ChooseParts = Object.ChooseParts | Получить свойство ([* ](1.md)) |
| --- | --- |
| Object.ChooseParts = ChooseParts | Установить свойство ([* ](1.md)) |
| ChooseParts = Object.GetChooseParts() | Получить свойство ([**](2.md)) |
| Object.SetChooseParts( ChooseParts ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_ChooseParts( &ChooseParts ) | Получить свойство |
| --- | --- |
| Object.put_ChooseParts( ChooseParts ) | Установить свойство |
  
Примечание.

Свойство позволяет получать и устанавливать компонент или массив компонентов, участвующих в операции.

Массив возвращается в виде массива SAFEARRAY компонентов LPDISPATCH (VT_ARRAY | VT_DISPATCH).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |