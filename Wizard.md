# Wizard

## Introduction

The Wizard is one of the main querying tools in Breedbase, as it allows to create fine-grained selections of data in the database.

## User interface

The user interface for the wizard is available at the URL ```/breeder/search```. An optional ```dataset_id``` will select the data to be displayed from the provided id specifying a dataset.

## Frontend and ackend implementation

The Wizard is a d3 application that queries the backend wit the help of the ```SGN::Controller::AJAX::BreederSearch``` class. For most of the queries, the Wizard will delegate to the ```CXGN::BreederSearch``` class, which can retrieve the information for any dimension, given a list of dimensions and a selection of items in each of the dimensions.

## Wizard and lists

Each dimension of the Wizard can be saved directly into a list. See the List pages for more information.

## Wizard and Datasets

The Wizard allows the selection to be saved in the database, known as a ```Dataset```. See the Dataset pages for more information.

These datasets are named by the user and can be used in various tools across the Breedbase site.







