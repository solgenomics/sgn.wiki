# Automated Image Analysis

## Introduction

Images stored in Breedbase can be subjected to automated analyses using a standardized protocol and store the results, usually keyed to a trait, into the database.

## User interface

The user interface to submit images to analysis is available on Breedbase at the URL ``` /tools/image_analysis ```. 

Images can be queried and selected from a list

![image_analysis_select](https://user-images.githubusercontent.com/11297346/135895801-d2953097-5d9d-42d9-aa49-9d628b7e979d.png)

Then users can pick an analysis service to submit them to 

![image_analysis_submit](https://user-images.githubusercontent.com/11297346/135896405-0daeb5d9-0711-4ac1-b50c-d6aef362be3c.png)

The analysis services are currently defined in ``` mason/tools/image_analysis.mas ```. This should be refactored into an entry in ``` sgn_local.conf ```.

Analysis progress is reported

![image_analysis_progress](https://user-images.githubusercontent.com/11297346/135896350-350a891d-98a9-48a1-bc7e-9682f435fae1.png)

Then results are displayed for review, with the option to save the scores as new phenotypes. 

![image_analysis_results](https://user-images.githubusercontent.com/11297346/135896207-d99e7efe-5096-451a-8142-9a3aa4350077.png)


## Backend implementation

### JSON call format

The structure of the call is defined as follows:

```
my $resp = $ua->post(
      "http://unet.mcrops.org/api",
      Content_Type => 'form-data',
      Content => [
          image => [
            '/home/production/volume/public/images/image_files_test/5b/73/32/47/f52d22ee4227e1c9049ef4b8/image-3.png',
            Content_Type => 'image/png'
          ],
      ]
    );
```

### JSON return format

```
{
               'image_name' => 'Sr9GHXyXCN_nrVV13r.JPG',
               'trait_value' => '33.75',
               'image_link' => 'http://unet.mcrops.org/api_results/Sr9GHXyXCN_nrVV13r.png',
               'trait_name' => 'CBSDpct | CO_334:0002078'
};
```

