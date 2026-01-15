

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


| » Нет разделов более высокого уровня « Пример использования функции ExternalMenuItem | Scroll |
| --- | --- |
  
Public Function ExternalMenuItem(ByVal number As Integer, itemType As Integer, command As Integer) As String

itemType = 3 '"ENDMENU"'

ExternalMenuItem = ""

command = -1

Select Case number

Case 1

itemType = 1 'MENUITEM'

ExternalMenuItem = "Создать деталь"

command = 1

Case 2

itemType = 2 'POPUP'

ExternalMenuItem = "Выпадающее меню_1"

command = -1

Case 3

itemType = 1 'MENUITEM'

ExternalMenuItem = "Деталь с фасками"

command = 2

Case 4

itemType = 0 'SEPARATOR'

ExternalMenuItem = ""

command = -1

Case 5

itemType = 1 'MENUITEM'

ExternalMenuItem = "Команда_3"

command = 3

Case 6

itemType = 3 'ENDMENU'

ExternalMenuItem = ""

command = -1

Case 7

itemType = 2 '"POPUP"'

ExternalMenuItem = "Выпадающее меню_2"

command = -1

Case 8

itemType = 1 '"MENUITEM"'

ExternalMenuItem = "Команда_4"

command = 4

Case 9

itemType = 3 '"ENDMENU"'

ExternalMenuItem = ""

command = -1

End Select

End Function

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |