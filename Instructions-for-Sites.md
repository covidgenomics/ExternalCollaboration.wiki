Instructions for Sites

Last updated 3/23/2021

The following documentation is intended for sites that plan to use the OMOP common data model (v 5.3.1) (CDM) to transmit COVID patient data to CDRN.

By choosing to submit in the OMOP CDM, you are also choosing to uphold [OHDSI THEMIS conventions](https://ohdsi.github.io/CommonDataModel/dataModelConventions.html). As such, you may receive notifications from the CDRN team for non-compliance with OMOP convention. Some may be permissible but others, such as the omission of required tables, may be deal breakers in getting your payload included in the CDRN release set. We appreciate your help in resolving these errors and contributing to this important research project.

The most important thing to know: **We are here to help!** If you need support during any part of the phenotyping, data extraction, or data submission process, please put in a GitHub Issue. We are committed to responding to these issues within one business day.


## Contents
* [Governance Prerequisites](#governance)
* [Technical Requirements and Recommendations](#tech_req)
* [Data Submission Process Overview](#data_submission)
    * [Important Notes for Preparing Your Submission](#important)
    * [Preferred Approach: Python Exporter](#preferred1)
    * [Alternative Approach: SQL Scripts](#alternative)
	* [The Manifest Table](#manifest)
	* [Examples](#examples)

## Governance Prerequisites for Running Data Scripts <a name="governance"></a>

Before running these scripts and transmitting data, ensure that all applicable governance documentation have been fully executed between your site and CDRN.

## Technical Requirements and Recommendations prior to Running Data Scripts <a name="tech_req"></a>

In order for our scripts to run properly, the person running them will need enough access to your CDM database to issue a CREATE TABLE statement (e.g. read/write permissions to a schema in the same cluster you store your CDM). *Note: This can be done in scratch schema parallel to your CDM schema.* 

**1. _Load non-LOINC-coded COVID-related labs, if not already doing so._**

In order to provide the richest data to CDRN, we highly recommend loading at least a subset of non-LOINC-coded labs into your [MEASUREMENT table](https://ohdsi.github.io/CommonDataModel/cdm531.html#measurement), if you are not already. Where possible, these codes should be translated from SOURCE_CONCEPTS into STANDARD_CONCEPTs. If you are not able to load _all_ non-LOINC-coded labs, the minimum set to load are non-LOINC-coded COVID-related tests. 

**2. _Load COVID-related labs with qualitative results, if not already doing so._**

We also highly recommend loading at least a subset of labs with qualitative results into your [MEASUREMENT table](https://ohdsi.github.io/CommonDataModel/cdm531.html#measurement), if you are not already. If you are not able to load _all_ labs with qualitative results, the minimum set to load are COVID-related tests (which will generally have qualitative results). Note that the phenotype utilizes VALUE_AS_CONCEPT fields to ascertain lab-confirmed diagnoses of COVID-19. _The [VALUE_AS_CONCEPT field](https://ohdsi.github.io/CommonDataModel/cdm531.html#measurement) is intended to be the field where categorical test results are mapped to standard concepts in the [‘Meas Value’ domain](https://athena.ohdsi.org/search-terms/terms?domain=Meas+Value)._ Below are a list of categorical results that can be mapped to VALUE_AS_CONCEPT_IDs:
<table>
<tr>
<td><strong>VALUE_AS_CONCEPT_ID</strong>
</td>
<td><strong>Description</strong>
</td>
</tr>
<tr>
<td><a href="https://athena.ohdsi.org/search-terms/terms/4126681">4126681</a></td>
<td>Detected</td>
</tr>
<tr>
<td><a href="https://athena.ohdsi.org/search-terms/terms/45877985">45877985</a></td>
<td>Detected</td>
</tr>
<tr>
<td><a href="https://athena.ohdsi.org/search-terms/terms/45884084">45884084</a></td>
<td>Positive</td>
</tr>
<tr>
<td><a href="https://athena.ohdsi.org/search-terms/terms/9191">9191</a></td>
<td>Positive</td>
</tr>
<tr>
<td><a href="https://athena.ohdsi.org/search-terms/terms/4181412">4181412</a></td>
<td>Present</td>
</tr>
<tr>
<td><a href="https://athena.ohdsi.org/search-terms/terms/45879438">45879438</a></td>
<td>Present</td>
</tr>
<tr>
<td><a href="https://athena.ohdsi.org/search-terms/terms/45881802">45881802</a></td>
<td>Reactive</td>
</tr>
<tr>
<td><a href="https://athena.ohdsi.org/search-terms/terms/45878583">45878583</a></td>
<td>Negative</td>
</tr>
<tr>
<td><a href="https://athena.ohdsi.org/search-terms/terms/9189">9189</a></td>
<td>Negative</td>
</tr>
<tr>
<td><a href="https://athena.ohdsi.org/search-terms/terms/45876469">45876469</a></td>
<td>Confirm Negative</td>
</tr>
<tr>
<td><a href="https://athena.ohdsi.org/search-terms/terms/45876469">45876469</a></td>
<td>Confirm Negative</td>
</tr>
<tr>
<td><a href="https://athena.ohdsi.org/search-terms/terms/45880296">45880296</a></td>
<td>Not detected</td>
</tr>
<tr>
<td><a href="https://athena.ohdsi.org/search-terms/terms/9190">9190</a></td>
<td>Not detected</td>
</tr>
</table>

For additional assistance during ETL, consult the OHDSI community coding guidance issued here: [https://github.com/OHDSI/Covid-19/wiki/Release](https://github.com/OHDSI/Covid-19/wiki/Release). You may also reach out to the OHDSI EHR Working Group, who meet every other Friday at 10AM EST (Check: [The EHR Data to OMOP CDM Workgroup OHDSI Forum Thread](https://forums.ohdsi.org/t/ehr-data-to-omop-cdm-work-group/5222/) to know when the next meeting will occur), for additional guidance and to discuss questions around newly released coding.

**3. _Load the LOCATION  table, if not already doing so._**

If you are not already loading patient ZIPs (and/or city/state) into LOCATION table, we recommend at least loading the most current ZIP (and/or city/state) for patients in the data mart (not worrying about the history).

**4. _Ensure data meets the definition of a HIPAA limited dataset and obfuscate data that could identify your site._**

If your CDM contains any HIPAA identifiers other than dates and zip code, please remove or obfuscate them prior to transmitting data. For example, if PERSON_ID  is populated with a medical record number identifier, replace it with an encrypted ID. Additionally, if you use National Provider Identifier (NPI) to populate PROVIDERID, replace it with a non-public ID.   

**5. _Refresh the CDRN subset of your CDM at least every other week._**

Ideally, sites will transmit data to CDRN on biweekly basis -- though we encourage more frequently if your site has the ability to do so. It is not necessary to refresh your entire CDM that often, if you are able to limit the refresh to the CDRN subset. Your ETL team should utilize [ATHENA](https://athena.ohdsi.org/) to understand when new OMOP vocabulary mappings will be released. At a minimum, vocabularies should be updated at least once a month. 

While you may choose to update your CDM at a more frequent rate (such as nightly), it is okay to update the vocabularies on a less frequent basis. It is unlikely that the OMOP vocabulary will be updated more frequently than every other week. It is at the site's discretion on what the cadence. Failure to update OMOP vocabularies may result in missing concepts and underreporting of case counts.

If this rate of refresh is not feasible for your site, we will happily work with you on that--please contact us.

**6. _Ensure you have populated the minimum necessary tables for the OMOP CDM._**

As you build your OMOP CDM, we understand that some OMOP domains/tables may not be applicable to your site-level use cases. In the extract script, we are pulling the [PERSON](https://ohdsi.github.io/CommonDataModel/cdm531.html#person), [OBSERVATION_PERIOD](https://ohdsi.github.io/CommonDataModel/cdm531.html#observation_period), [VISIT_OCCURRENCE](https://ohdsi.github.io/CommonDataModel/cdm531.html#visit_occurrence), [CONDITION_OCCURRENCE](https://ohdsi.github.io/CommonDataModel/cdm531.html#condition_occurrence), [DRUG_EXPOSURE](https://ohdsi.github.io/CommonDataModel/cdm531.html#drug_exposure), [PROCEDURE-OCCURRENCE](https://ohdsi.github.io/CommonDataModel/cdm531.html#procedure_occurrence), [MEASUREMENT](https://ohdsi.github.io/CommonDataModel/cdm531.html#measurement), [OBSERVATION](https://ohdsi.github.io/CommonDataModel/cdm531.html#observation), [LOCATION](https://ohdsi.github.io/CommonDataModel/cdm531.html#location), [CARE_SITE](https://ohdsi.github.io/CommonDataModel/cdm531.html#care_site), [PROVIDER](https://ohdsi.github.io/CommonDataModel/cdm531.html#provider), [DRUG_ERA](https://ohdsi.github.io/CommonDataModel/cdm531.html#drug_era), [CONDITION_ERA](https://ohdsi.github.io/CommonDataModel/cdm531.html#condition_era), and [DEATH](https://ohdsi.github.io/CommonDataModel/cdm531.html#death) tables.  

**WARNING:** If you are missing a table, **we need you to create an empty shell table** and notify CDRN of the reason for excluding this table. 

Sites often ask if the OBSERVATION_PERIOD table is required. The OBSERVATION_PERIOD is a table that is required for downstream analytics. It establishes, as best as we are able, a valid period of time that someone is observed in a database. Since each data asset/data partner usually has different understandings of how their patients move in and out of their system we don't have a good "rule of thumb" for how to define an observation period in mass. Essentially, it should be the time period where you are reasonably confident that any interaction with the health care system would be captured in the data. Therefore, we really want sites to do this themselves because they know their data best. If this is not possible or you are missing other tables, please reach out to the Phenotype & Data Acquisition team.

**7. _Ensure your ERA tables are populated._**

The OMOP CDM stores verbatim data from the source across various clinical domains, such as records for conditions, drugs, procedures, and measurements. In addition, to assist the analyst, the CDM also provides some derived tables, based on commonly used analytic procedures. For example, the [Condition_era](https://github.com/OHDSI/CommonDataModel/wiki/CONDITION_ERA) table is derived from the [Condition_occurrence](https://github.com/OHDSI/CommonDataModel/wiki/CONDITION_OCCURRENCE) table and the [Drug_era](https://github.com/OHDSI/CommonDataModel/wiki/DRUG_ERA)  is derived from the [Drug_exposure](https://github.com/OHDSI/CommonDataModel/wiki/DRUG_EXPOSURE) table. An era is defined as a span of time when a patient is assumed to have a given condition or exposure to a particular active ingredient. For network research, such as CDRN, it is essential to populate ERA tables such that downstream analytical methods/tools can utilize this information (e.g. ERA tables are required for using [FeatureExtraction](https://github.com/OHDSI/FeatureExtraction)). It is suggested to run ERA scripts at the time of your latest ETL. The CDRN Extract Scripts are written to consume ERA tables directly from the OMOP CDM holders. It is our belief that the derivation process should happen as close to the source as possible. If you need assistance populating your ERA tables, there are [scripts available from the OHDSI community](https://github.com/OHDSI/CommonDataModel/tree/master/CodeExcerpts/DerivedTables). We appreciate your assistance in populating these tables for network research.

## Data Submission Process Overview <a name="data_submission"></a>

The following is the process for submitting data to CDRN. Sites may choose from two approaches: 

*	**Preferred Approach**: All sites are strongly encouraged to use the Python Exporters found in the Exporter folder. This will ensure uniform data exports, which is critical to the data harmonization process. 
*	**Alternative Approach**: Alternatively, sites may run the phenotype and extract SQL independent of the Python Exporter script. If your site chooses this option, please closely review and follow the export specifications outlined in this documentation.

If you are interested in using the Python Exporter but have questions, please submit a GitHub Issue. We'd be happy to help you out.

### Important Notes for Preparing Your Submission <a name="important"></a>

*	Phenotype and extract scripts may change over time--we will send out communications when a change has been made that will require you to update the scripts you’re using.

*	PERSON_ID must remain consistently associated with the same patient over time and across refreshes. 

*	Each time you run the scripts, you will export all the data for the whole cohort back to 1/1/2018 (a full truncate and reload). That is to say, consistent with THEMIS conventions, we will not do incremental loads, where you’re only loading records that have changed since the prior run.

### Preferred Approach 1: Python Exporter <a name="preferred1"></a>

Please attempt to run the Python Exporter "as is", only modifying as described in the readme or this documentation. If you experience an error when running the Python Exporter, please submit a GitHub Issue before making any customizations. We will attempt to resolve issues centrally, in order to ensure consistency across sites. 

The Python Exporter will: 
1. Run phenotype script.
2. Run extract script, one at a time. 
3. Extract results to individual files using our directory structure, naming conventions, file format.
4. Zip extract. 
5. Transmit to CDRN. (Connection information will be provided by CDRN.)

Preparing to run the Python Exporter. 
1. If not already installed, please download and install the latest version of Python (3.0 or higher).
2. In this GitHub repository, navigate to phenotype_
3. Review and complete steps to define how "positive" COVID lab results appear in your data. See as [Defining a "Positive" COVID Lab](https://github.com/National-COVID-Cohort-Collaborative/Phenotype_Data_Acquisition/wiki/Defining-a-%22Positive%22-COVID-Lab) for instructions. 
4. In this GitHub repository, navigate to the ExtractScripts folder and download or copy the extract script with _your_ RDBMS’s name in the filename. This file contains individual SQL statements to extract the desired fields from each of the relevant tables.
5. In this GitHub repository, navigate to the Exporters folder and download or copy the PythonExporter. Please review the PythonExporter readme for further instructions.

### Alternative Approach: SQL Scripts <a name="alternative"></a>

Before running the SQL scripts, please closely review the following documentation. It is important for all sites using the raw SQL to closely review and follow structure and formatting requirements outlined here. If you have any questions, please submit a GitHub Issue. 

Please attempt to run the SQL scripts "as is", only modifying as described in this documentation. If you experience an error when running the SQL scripts, please submit a GitHub Issue before making any customizations. We will attempt to resolve issues centrally, in order to support consistency across sites. 

1. In this GitHub repository, navigate to the Phenotype Script (“CDRN_phenotype_omop_mssqlserver.sql”).
2. Review and complete steps to define how "positive" COVID lab results appear in your data. See as [Defining a "Positive" COVID Lab](https://github.com/National-COVID-Cohort-Collaborative/Phenotype_Data_Acquisition/wiki/Defining-a-%22Positive%22-COVID-Lab) for instructions. 
3. Run the phenotype code in your CDM. 
4. Back in GitHub, navigate to the Extract Scripts (“CDRN_extract_omop_mssqlserver.sql”)
    *   **Note**: Please do not replace these scripts by just running a “SELECT *” on the relevant tables. Our scripts drop certain fields, transform others, and may update over time.
5. Before you run the extract script, you will need to make the following adjustments: 
	* Adjust the SQL for the MANIFEST table to fit your site. (See “The Manifest Table” section below for details.) This includes adding your site name, contact information, CDM information, etc. 
	* Replace @cdmDatabaseSchema and @resultsDatabaseSchema with your local schema details. 
6. Review the following formatting requirements for the extract. It is imperative that the extract follows these specifications **exactly** to support the harmonization process. A sample of the expected format can be found at the end of this document.
    *   The first row should contain the names of the column headers. 
    *   All data, regardless of data type, should be enclosed in double quotes.
    *   The output of each statement is exported to individual pipe-delimited (“|”) CSV files. 
    *   Required file names for each extract file can be found in the "OUTPUT_FILE" tag in the comment above the corresponding SQL statement. For example, the extract file for condition_occurrence should be  CONDITION_OCCURRENCE.csv, and the extract file for the MANIFEST table should be MANIFEST.csv. 
7. Create directory structure as follows: 
	*	Name directory as follows: site_cdm_yyyymmdd (Ex: TRDW_OMOP_20200504).
	*	Create subdirectory entitled "DATAFILES". 
8. Run the extract scripts one at a time, dumping the output of each statement into individual pipe-delimited ("|") CSV files, into the appropriate location in the directory. DATA_COUNTS and MANIFEST extracts should be exported to the root level. All other extracted tables should be placed within a subdirectory called "DATAFILES."

	Note: The file "EXTRACT_VALIDATION" _should_ be empty. This means you do not have duplicate primary keys. If it is not empty, this means you have duplicate primary keys that should be investigated.
	
9.  Once all extracts are complete, zip up their containing folder. Name the folder with the following convention: site_cdm_yyyymmdd.zip (Ex: TRDW_OMOP_20200504.zip).
10. SFTP the zip file to the destination server. Connection information will be provided by NCATS.

### The Manifest Table <a name="manifest"></a>

With each data payload, we need a table containing information about the sending site, as well as some metadata about the extract. The table below defines the fields we are requesting that each site provide.

Please edit the SQL in the extract script to fill in the necessary data for your site before running the extract. For many of the fields, you’ll be able to submit the same information each time. Other fields should be able to be updated dynamically. 

<table>
  <tr>
   <td><strong>Field name</strong>
   </td>
   <td><strong>Definition</strong>
   </td>
   <td><strong>Sample value</strong>
   </td>
   <td><strong>Static or changing</strong>
   </td>
  </tr>
  <tr>
   <td>SITE_ABBREV
   </td>
   <td>Unique abbreviation for your site
   </td>
   <td>“Tufts”
   </td>
   <td>Static
   </td>
  </tr>
  <tr>
   <td>SITE_NAME
   </td>
   <td>Full name of your site
   </td>
   <td>“Tufts University”
   </td>
   <td>Static
   </td>
  </tr>
  <tr>
   <td>CONTACT_NAME
   </td>
   <td>Full name of CDRN technical contact at your site 
   </td>
   <td>“Jane Doe”
   </td>
   <td>Static
   </td>
  </tr>
  <tr>
   <td>CONTACT_EMAIL
   </td>
   <td>Email address of CDRN technical contact at your site
   </td>
   <td>“jane_doe@ohdsi.org”
   </td>
   <td>Static
   </td>
  </tr>
  <tr>
   <td>CDM_NAME
   </td>
   <td>“OMOP”
   </td>
   <td>Static
   </td>
  </tr>
  <tr>
   <td>CDM_VERSION
   </td>
   <td>Numbered version of your chosen CDM
   </td>
   <td>“5.3.1”
   </td>
   <td>Static
   </td>
  </tr>
  <tr>
   <td>VOCABULARY_VERSION
   </td>
   <td>Version of OMOP vocabulary in use for this data pull.
   </td>
   <td>"v5.0 19-MAY-20"
   </td>
   <td>Will change if you update your vocabulary tables at your site
   </td>
  </tr>
  <tr>
   <td>CDRN_PHENOTYPE_YN
   </td>
   <td>Enter Y if you are using the CDRN phenotype code to define your cohort; enter N if you are using a local definition (rare)
   </td>
   <td>“Y”
   </td>
   <td>Static
   </td>
  </tr>
<tr>
   <td>CDRN_PHENOTYPE_VERSION
   </td>
   <td>Numbered version of phenotype. (Change to “NA” if not using the CDRN phenotype)
   </td>
   <td>“1.0”
   </td>
   <td>Automatically populated from phenotype code
   </td>
  </tr>
  <tr>
   <td>SHIFT_DATE_YN
   </td>
   <td>Enter Y if your site is shifting dates prior to submission, otherwise enter N. Note: Date shifting is <b>not</b> required and, indeed, it is preferred for sites <b>not</b> to date shift prior to submission. 
   </td>
   <td>“Y”
   </td>
   <td> Static 
   </td>
  </tr>
  <tr>
   <td>MAX_NUM_SHIFT_DAYS
   </td>
   <td>The maximum number of days that you are shifting dates. Write Unknown if you do not know and NA if you do not shift dates.
   </td>
   <td>“30”
   </td>
   <td> Static
   </td>
  </tr>
  <tr>
   <td>RUN_DATE
   </td>
   <td>Date the current extract was run.
   </td>
   <td>“2020-05-05”
   </td>
   <td>Changing (use SYSDATE)
   </td>
  </tr>
  <tr>
   <td>UPDATE_DATE
   </td>
   <td>Date for which the data in this extract is current (i.e., the maximum date present in your dataset) 
   </td>
   <td>“2020-05-04”
   </td>
   <td>Changing (use SYSDATE - # days latency at your site)
   </td>
  </tr>
  <tr>
   <td>NEXT_SUBMISSION_DATE
   </td>
   <td>Date on which you will submit your next extract
   </td>
   <td>“2020-05-07”
   </td>
   <td>Changing (use SYSDATE + # days between submissions)
   </td>
  </tr>
</table>



### Examples <a name="examples"></a>

**Example of Required File Format for Submission: DIAGNOSIS table, 4 rows of data**
```
"OBSERVATAION_PERIOD_ID"|"PERSON_ID"|"OBSERVATION_PERIOD_START_DATE"|"OBSERVATION_PERIOD_END_DATE"|"PERIOD_TYPE_CONCEPT_ID"|
"1"|"1"|"2008-01-03"|"2010-11-05"|"44814722"|"2"|"2"|"2008-10-04"|"2010-11-01"|"44814722"|"3"|"3"|"2008-01-19"|"2010-10-10"|"44814722"|"4"|"4"|"2009-06-24"|"2010-08-10"|"44814722"|
```

