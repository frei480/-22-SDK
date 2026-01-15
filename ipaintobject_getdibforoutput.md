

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Окна документа ](ba1782194.md) > [OpenGL ](ba1848735.md) > [Интерфейс IPaintObject ](ipaintobject.md) > [IPaintObject - методы ](ipaintobject_methods.md) GetDIBForOutput - Создать растровое изображение документа в объект «проекция файла» для дорисовки | Scroll [ [ [ ](ipaintobject_gethwnd.md "К следующему разделу")](ipaintobject_methods.md "На уровень выше")](ipaintobject_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ipaintobject.md)

Синтаксис Automation:

BSTR GetDIBForOutput();

Синтаксис COM:

HRESULT GetDIBForOutput ([out, retval] BSTR* mapFileName);

Возвращаемое значение:

| Имя созданного объекта «проекция файла». | \- в случае успешного завершения. |
| --- | --- |
  
Примечание:

Создает объект «проекция файла» (объект ядра в Windows, создаваемый для организации совместного использования несколькими процессами одних и тех же блоков данных) для возможности дорисовки своей геометрии к изображению документа.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |