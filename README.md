PROJECT="AccountSearchApp"
BASE="$PROJECT/force-app/main/default"
mkdir -p "$BASE/classes" "$BASE/lwc/accountSearch"
cat > "$PROJECT/sfdx-project.json" << 'EOF'
{
  "packageDirectories": [
    {
    "path": "force-app",
      "default": true
    }
  ],
  "name": "AccountSearchApp",
  "namespace": "",
  "sfdcLoginUrl": "https://login.salesforce.com",
  "sourceApiVersion": "62.0"
}
EOF
cat > "$BASE/classes/AccountSearchController.cls" << 'EOF'
    @AuraEnabled(cacheable=true)
    public static List<Account> searchAccounts(String searchTerm) {
        String term = String.isBlank(searchTerm) ? '' : searchTerm.trim();
        String likeTerm = '%' + term + '%';
        return [
            SELECT Id, Name, Industry, AnnualRevenue, Phone
            FROM Account
            WHERE Name LIKE :likeTerm
            WITH SECURITY_ENFORCED
            ORDER BY Name
            LIMIT 50
        ];
    }
}
EOF
cat > "$BASE/classes/AccountSearchController.cls-meta.xml" << 'EOF'
<?xml version="1.0" encoding="UTF-8"?>
<ApexClass xmlns="http://soap.sforce.com/2006/04/metadata">
    <apiVersion>62.0</apiVersion>
    <status>Active</status>
</ApexClass>
EOF
cat > "$BASE/classes/AccountSearchControllerTest.cls" << 'EOF'
@IsTest
private class AccountSearchControllerTest {
    @TestSetup
    static void setup() {
        insert new List<Account>{
            new Account(Name = 'Acme Corporation', Industry = 'Manufacturing'),
            new Account(Name = 'Acme Holdings', Industry = 'Finance'),
            new Account(Name = 'Globex Inc', Industry = 'Technology')
        };
    }
    @IsTest
    static void testSearchByPartialName() {
        Test.startTest();
        List<Account> results = AccountSearchController.searchAccounts('acme');
        Test.stopTest();
        System.assertEquals(2, results.size(), 'Expected two Acme accounts');
        for (Account a : results) {
            System.assert(a.Name.containsIgnoreCase('acme'));
        }
    }
    @IsTest
    static void testBlankSearchReturnsAll() {
        Test.startTest();
        List<Account> results = AccountSearchController.searchAccounts('');
        Test.stopTest();
        System.assertEquals(3, results.size(), 'Blank term should return all accounts');
    }
    @IsTest
    static void testNoMatch() {
        Test.startTest();
        List<Account> results = AccountSearchController.searchAccounts('Nonexistent');
        Test.stopTest();
        System.assertEquals(0, results.size(), 'Expected no matches');
    }
}
EOF
cat > "$BASE/classes/AccountSearchControllerTest.cls-meta.xml" << 'EOF'
<?xml version="1.0" encoding="UTF-8"?>
<ApexClass xmlns="http://soap.sforce.com/2006/04/metadata">
    <apiVersion>62.0</apiVersion>
    <status>Active</status>
</ApexClass>
EOF
cat > "$BASE/lwc/accountSearch/accountSearch.html" << 'EOF'
<template>
    <lightning-card title="Account Search" icon-name="standard:account">
        <div class="slds-p-horizontal_medium">
            <lightning-input
                type="search"
                label="Search accounts by name"
                value={searchTerm}
                onchange={handleSearchChange}
                variant="label-hidden"
                placeholder="Type an account name..."
                class="slds-m-bottom_small">
            </lightning-input>
            <template if:true={isLoading}>
                <lightning-spinner alternative-text="Loading" size="small"></lightning-spinner>
            </template>
            <template if:true={hasError}>
                <p class="slds-text-color_error">{errorMessage}</p>
            </template>
            <template if:true={hasResults}>
                <lightning-datatable
                    key-field="Id"
                    data={accounts}
                    columns={columns}
                    hide-checkbox-column>
                </lightning-datatable>
            </template>
            <template if:true={showEmpty}>
                <p class="slds-text-color_weak">No accounts match "{searchTerm}".</p>
            </template>
        </div>
    </lightning-card>
</template>
EOF
cat > "$BASE/lwc/accountSearch/accountSearch.js" << 'EOF'
import { LightningElement, wire, track } from 'lwc';
import searchAccounts from '@salesforce/apex/AccountSearchController.searchAccounts';
const COLUMNS = [
    { label: 'Account Name', fieldName: 'Name', type: 'text' },
    { label: 'Industry', fieldName: 'Industry', type: 'text' },
    { label: 'Phone', fieldName: 'Phone', type: 'phone' },
    {
        label: 'Annual Revenue',
        fieldName: 'AnnualRevenue',
        type: 'currency',
        typeAttributes: { currencyCode: 'USD' }
    }
];
const DEBOUNCE_MS = 300;
export default class AccountSearch extends LightningElement {
    @track searchTerm = '';
    debouncedTerm = '';
    columns = COLUMNS;
    accounts = [];
    errorMessage;
    isLoading = true;
    _timeout;
    handleSearchChange(event) {
        this.searchTerm = event.target.value;
        clearTimeout(this._timeout);
        this._timeout = setTimeout(() => {
            this.debouncedTerm = this.searchTerm;
        }, DEBOUNCE_MS);
    }
    @wire(searchAccounts, { searchTerm: '$debouncedTerm' })
    wiredAccounts({ data, error }) {
        if (data) {
            this.accounts = data;
            this.errorMessage = undefined;
            this.isLoading = false;
        } else if (error) {
            this.accounts = [];
            this.errorMessage = error.body?.message || 'An unexpected error occurred.';
            this.isLoading = false;
        }
    }
    get hasResults() {
        return !this.isLoading && !this.hasError && this.accounts.length > 0;
    }
    get showEmpty() {
        return !this.isLoading && !this.hasError && this.accounts.length === 0;
    }
    get hasError() {
        return !!this.errorMessage;
    }
}
EOF
cat > "$BASE/lwc/accountSearch/accountSearch.js-meta.xml" << 'EOF'
<?xml version="1.0" encoding="UTF-8"?>
<LightningComponentBundle xmlns="http://soap.sforce.com/2006/04/metadata">
    <apiVersion>62.0</apiVersion>
    <isExposed>true</isExposed>
    <masterLabel>Account Search</masterLabel>
    <description>Search accounts by name and view results in a table.</description>
    <targets>
        <target>lightning__AppPage</target>
        <target>lightning__HomePage</target>
        <target>lightning__RecordPage</target>
        <target>lightning__Tab</target>
       <target>lighting Tab</target>
      <target>lighting Open</target>
      target>lighting closed</targets>
  
    </targets>
</LightningComponentBund>
