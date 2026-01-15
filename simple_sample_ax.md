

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


| [Создание прикладных библиотек ](libraries_create.md) > [Оформление прикладных библиотек типа ActiveX ](cr119224.md) Пример простейшей программы в среде VB, оформленной в виде ActiveX библиотеки КОМПАС | Scroll [ [ [ ](cr154576.md "К следующему разделу")](cr119224.md "На уровень выше")](lib_actx_common.md "К предыдущему разделу") |
| --- | --- |
  
Dim iKompasObject As Object 'KompasObject

Dim iDocument2D As Object 'ksDocument2D

Public Function GetLibraryName() As String

GetLibraryName = “Самая простая библиотека”

End Function

Public Sub ExternalRunCommand(ByVal command As Integer, ByVal mode As Integer, ByVal Kompas As Object)

Set iKompasObject = Kompas

If iKompasObject Is Nothing Then

Exit Sub

End If

Set iDocument2D = iKompasObject.ActiveDocument2D

If iDocument2D Is Nothing Then

Exit Sub

End If

iKompasObject.ksMessage “Строим отрезок!”

iDocument2D.ksLineSeg 10, 10, 100, 100, 1 ' x1, y1, x2, y2, тип линии - основная

End Sub

Функция [ExternalRunCommand](externalruncommand.md) \- аналог функции [LibraryEntry](libraryentry.md). Ее наличие обязательно, так как именно ему передает управление КОМПАС при обращении к библиотеке. В данном случае она обеспечивает выдачу сообщения и построение одного единственного объекта чертежа - отрезка.

Подразделы:

[Функции ](cr154576.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |