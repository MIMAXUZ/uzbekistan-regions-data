
# 🌍 Regions, Districts &amp; Quarters Database

Full Database of regions Uzbekistan available in JSON, SQL  &amp; CSV Format All Regions, Districts &amp; Quarters with Latin, Cyrillic and Russian versions.


## Formats Available
- JSON
- SQL
- XML
- PLIST (Soon)
- YAML (Soon)
- CSV

## Distribution Files Info
File | JSON | SQL | XML | PLIST | YAML | CSV
:------------ | :-------------| :-------------| :------------- |:-------------|:-------------|:-------------
Regions / Cities | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark:
Districts | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark:
Quarters | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark:

## Database Backups
File | MySQL >= 5.6 | SQL Server >= 2017
:------------ | :-------------| :-------------
regions_mysql.sql | :white_check_mark: | N/A 
UzbekistanDB.bak | N/A | :white_check_mark: 

# Database Scheme Diagram

![Области, города, поселки, районы узбекистана ](database_scheme.png )


## Insights
Total Regions : 14 <br>
Total Regions/Cities : 209 <br>
Total Towns/Districts : 2,645 <br>
Total Quarters (MFY) : 0 <br>

Last Updated On : 14th December 2026

## Change logs
### 🆕 14th December 2026

Districts, towns and villages are synchronized with the latest SOATO classifier.

- **Moved:** 19 towns and villages linked to their current districts (Ko'kdala, Bo'zatov, Bandixon, Tuproqqal'a, Konimex)
- **Added:** 5 new records: Bobur, Yettitom, Ko'k O'zek, Iyshan qala, Qizil jar
- **Removed:** 2 obsolete records: `districts` ID 8574 (Baxt), `villages` ID 1079 (G'ozg'on)
- **Renamed:** Bo'z tumani => Bo'ston tumani, Marxamat tumani => Marhamat tumani, Sh.Rashidov tumani => Sharof Rashidov tumani
- **Fixed:** mixed Latin/Cyrillic letters and misspelled names

> ⚠️ Two IDs were removed and 19 records changed their `district_id`. Check your foreign keys before updating. The MSSQL backup is not updated in this version.

### 9th April 2025

- Added SOATO (System of Designation of Administrative-Territorial Entities)
- Deprecated **Quarters** data (Available old data in MSSQL backups)
- Fixed bugs

Click **[here](https://github.com/MIMAXUZ/uzbekistan-regions-data/wiki/Update-History)** to read more about the change logs for all the latest updates.

## Notes
```
There may be gaps between this information. 
Let us know if the information is incorrect or not entered!
```


## Contributors

Thanks goes to these wonderful people ([emoji key](https://allcontributors.org/docs/en/emoji-key)):

<table>
  <tr>
    <td align="center">
		<a href="https://github.com/kenjebaev">
			<img src="https://avatars.githubusercontent.com/u/20373911?s=400&u=f63aa7e2ee85e7a0880d9fa96340495ce5242497&v=4" width="80px;" alt="Taiizor"/>
			<br/>
			<sub>
				<b>Kenjebaev</b>
			</sub>
		</a>
		<br/>
		<a href="https://github.com/MIMAXUZ/uzbekistan-regions-data/commits?author=kenjebaev" title="Code">💻</a>
		<a href="http://www.kenjebaev.uz" title="Ideas & Planning, Feedback">😊</a>
	</td>
    <td align="center">
		<a href="https://github.com/mimaxuz">
			<img src="https://avatars.githubusercontent.com/u/16282754?s=400&u=b985ed5ee400fbf070cd7d6e112d420fec29e3c7&v=4" width="80px;" alt="JTOne123"/>
			<br/>
			<sub>
				<b>MIMAXUZ</b>
			</sub>
		</a>
		<br/>
      <a href="https://github.com/MIMAXUZ/uzbekistan-regions-data/commits?author=kenjebaev" title="Code">💻</a>
		<a href="http://www.yaqubov.info" title="Ideas & Planning, Feedback">😊</a>
	</td>
	<td align="center">
		<a href="https://github.com/Yakubov01">
			<img src="https://avatars.githubusercontent.com/u/16282754?s=400&u=b985ed5ee400fbf070cd7d6e112d420fec29e3c7&v=4" width="80px;" alt="JTOne123"/>
			<br/>
			<sub>
				<b>Yakubov01</b>
			</sub>
		</a>
		<br/>
      <a href="https://github.com/MIMAXUZ/uzbekistan-regions-data/commits?author=kenjebaev" title="Code">💻</a>
		<a href="http://www.yaqubov.info" title="Ideas & Planning, Feedback">😊</a>
	</td>
  </tr>
</table>

Contributions of any kind welcome! We look forward to all the helpers...


## Follow me at
<a href="https://github.com/mimaxuz/"><img alt="Github @mimaxuz" src="https://img.shields.io/static/v1?logo=github&message=Github&color=black&style=flat-square&label=" /></a> 
<a href="https://www.linkedin.com/in/mimaxuz/"><img alt="LinkedIn @mimaxuz" src="https://img.shields.io/static/v1?logo=linkedin&message=LinkedIn&color=black&style=flat-square&label=&link=https://twitter.com/mimaxuz" /></a>

## Suggestions / Feedbacks
```
Suggestions & Feedbacks are Most Welcome
oktam[at]yaqubov[dot]info
```

That's all Folks. Enjoy😊!
