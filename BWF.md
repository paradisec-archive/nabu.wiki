# BWF File Creation

We are exploring whether we can create the BWF files for archival storage using the open source tool, [BWFMetaEdit](https://mediaarea.net/BWFMetaEdit).

Currently nabu creates an XML file like the one below to add to the BWF file

```xml
<REPORT>
    <BEXTDATA>
        <DESCRIPTION>
            Language: &quot;Jingpho&quot; kac;
            Country: MM;
            Notes: Animated folktale.
        </DESCRIPTION>
        <ORIGINATOR>Keita Kurabe</ORIGINATOR>
        <ORIGINATIONDATE>2023-02-19</ORIGINATIONDATE>
    </BEXTDATA>
    <QUALITYREPORT>
        <BASICDATA>
            <ARCHIVENUMBER>KK3-0097</ARCHIVENUMBER>
            <TITLE>Nhkum Tu Yau</TITLE>
            <OPERATOR></OPERATOR>
        </BASICDATA>
        <QUALITYEVENTS>
            <EVENT>
                <TYPE>IngestNotes0</TYPE>
                <COMMENT></COMMENT>
                <SAMPLECOUNT>0</SAMPLECOUNT>
            </EVENT>
        </QUALITYEVENTS>
    </QUALITYREPORT>
</REPORT>
```

This is generated from the following template in the nabu source code

```haml
%REPORT
    %BEXTDATA
        %DESCRIPTION
            - unless @item.subject_languages.empty?
                = "Language: \"#{@item.subject_languages.first.name}\" #{@item.subject_languages.first.code};"

            - unless @item.countries.empty?
                = "Country: #{@item.countries.first.code};"
                = "Notes: #{@item.description}."
        %ORIGINATOR= @item.collector_name
        %ORIGINATIONDATE= @item.originated_on
    %QUALITYREPORT
        %BASICDATA
            %ARCHIVENUMBER= @item.full_identifier
            %TITLE= @item.title
            %OPERATOR= @item.operator_name
        %QUALITYEVENTS
            %EVENT
                %TYPE IngestNotes0
                %COMMENT= @item.ingest_notes
                %SAMPLECOUNT 0
```

Handy references
  * [[https://mediaarea.net/BWFMetaEdit/core_doc_help]]
  * [[https://mediaarea.net/BWFMetaEdit/tech_view_help]]
