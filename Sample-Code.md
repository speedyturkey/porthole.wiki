Here are a couple of code samples.


### Using the BasicReport class

The BasicReport class requires only minimal configuration. The below report will send an email with an attachment called `YYYY-MM-DD Example Report.xslx`, which will contain data from the execution of `example_query.sql`.

```python
from porthole import BasicReport

def run_example():
    report = BasicReport(report_title='Example Report')
    report.build_file()
    report.create_worksheet_from_query(sheet_name="Sheet1", query={'filename': 'example_query'})
    report.to_recipients = ['example.recipient@email.com']
    report.cc_recipients = ['someone.else@email.com']
    report.subject = "Example Subject"
    report.message = "Here is your example report!"
    report.execute()

if __name__ == '__main__':
    run_example()
```

### Using the GenericReport class

The GenericReport class requires slightly more configuration but provides additional functionality. When executed, the below report will lookup recipients for the report with the report_name attribute of `sample_report`, and the report execution will be logged to a database chosen by the user. Additionally, if any errors take place during execution of the report, your project admin (as defined in your config.ini file) will receive a failure notification email with details on the error(s), and nothing will be sent to the actual report recipients.


```python
from bin.GenericReport import GenericReport

def main():
    report = GenericReport(report_name='sample_report', report_title='Sample Report')

    report.build_file()
    report.create_worksheet_from_query(
                                        query={'filename': 'sample_query', 'params': {'key': 'value'}},
                                        sheet_name='Sheet1',
                                        db='MyDB'
                                        )

    report.subject = "An Informative Report"
    report.message = "Please see attached!"
    report.execute()

if __name__ == '__main__':
    main()
```