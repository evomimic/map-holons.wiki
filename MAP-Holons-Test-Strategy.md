# MAP testing follows two general approaches:
  1. Sweetests leverage Rust's [rstest](https://app.capacities.io/5b8fa8cb-93e4-49ef-a28d-a7b25cd445b4/2ac07cf0-6bba-4698-987a-b289fe408e2b) testing framework. 
  2. Tryorama tests leverages Holochain's [Tryorama](https://app.capacities.io/5b8fa8cb-93e4-49ef-a28d-a7b25cd445b4/3183dcce-255e-411e-b1c5-0d27153c2faf) JavaScript-based testing framework.

## Sweetest Integration Tests 

Sweetest (which really should be "sweettests", but spell checkers invariably want to take out the extra "t" so we've given up fighting it and just call them "sweetests") supports unit and integration testing of holochain applications from a purely Rust environment (no JavaScript coding required). These tests leverage the rstest testing framework.  
 
### [rstest](https://app.capacities.io/5b8fa8cb-93e4-49ef-a28d-a7b25cd445b4/2ac07cf0-6bba-4698-987a-b289fe408e2b)rstest_dance_tests Function

Sweetests are organized around a set of test cases. Since the external API to the MAP guest is organized around dances, all integration testing is driven from the dances crate -- specifically, the `rstest_dance_tests` function defined in the `dances_tests.rs` module.

async fn rstest_dance_tests(#[case] input: Result<DancesTestCase, HolonError>)
Notice this function is parameterized by #[case]. Preceding the function declaration with one or more #[case] statements allows selective control over which test cases are invoked in any given test run. For example, the following code will result in rstest_dance_tests being invoked twice -- once for the simple_undescribed_create_holon_test case and once for the simple_add_related_holon_test case. Each test case is invoked asynchronously and independently from other test cases.

```
#[rstest]
#[case::simple_undescribed_create_holon_test(simple_create_holon_fixture())]
#[case::simple_add_related_holon_test(simple_add_remove_related_holons_fixture())]

#[tokio::test(flavor = "multi_thread")]
async fn rstest_dance_tests(#[case] input: Result<DancesTestCase, HolonError>)
```

Each case has an associated fixture function that sets up the test steps and associated data for that test case and returns a `DancesTestCase` object that is passed as an input parameter to the rstest_dance_tests function. Every test case follows the same basic flow:
1. _**Initialization**_ -- sets up tracing, a mock conductor, an empty `HolonsContext`, and an empty `test_state`. Note that `test_context` is different from the `fixture_context` used by the fixture and the `guest_context` used by the back-end (guest-side) during dance execution.
2. _**Test Step Execution**_. Unpack the test case and iterate through the steps for that test case. Matching on the test step allows different `execute_xxx` functions to be dispatched for each kind of test step. 

The `test_state` accumulates state as the test case progresses and a mutable reference to it is passed into every test step executor. 

```
pub struct DanceTestState {
    pub session_state: SessionState,
    pub created_holons: BTreeMap<MapString, Holon>,
}
```

The `session_state` field holds the state that is ping-ponged back and forth between client and guest. The `created_holons` map allows holons that have been successfully committed during the execution of this test case to be retrieved via their key in later test steps.

```
// from dances/src/session_state.rs
pub struct SessionState {
    staging_area: StagingArea,
    local_holon_space: Option<HolonReference>,
}

// from dances/src/staging_area.rs
pub struct StagingArea {
    staged_holons: Vec<Holon>,         // Contains all holons staged for commit
    index: BTreeMap<MapString, usize>, // Allows lookup by key to staged holons for which keys are defined
}
```

The `session_state` is included as part of the `DanceRequest` by the `build_xxx_` function. It is part of every dance call and is restored from the `DanceResponse` when a response is received.

```let response: DanceResponse = conductor.call(&_cell.zome("dances"), "dance", valid_request).await;
_test_state.session_state = response.state.clone();
```

## Test Fixtures
Each case has an associated fixture function that sets up the test steps and associated data for that test case and returns a `DancesTestCase` object that is passed as an input parameter to the `rstest_dance_tests` function. The fixture can stage a set of holons and relationships in its `fixture_context`. Such holons can be supplied to the `test_steps` the fixture is setting up in order to supply the data required by that `test_step`. 

## Test Data Types

We have defined a set of data structures and protocols designed to make it easier to quickly define test cases.  
DanceTestStep
Each test case is composed of a set of test steps. Test steps are defined independently so that may be reused in different test cases. The DanceTestStep enum defines the set of available test steps and the data associated with each test step. Here is an excerpt:
pub enum DanceTestStep {
  AbandonStagedChanges(StagedReference, ResponseStatusCode), // Marks a staged Holon as 'abandoned'
    AddRelatedHolons(
        StagedReference,
        RelationshipName,
        Vec<HolonReference>,
        ResponseStatusCode,
        Holon,
    ), // Adds relationship between two Holons
    Commit,      
  
}
Each test step generally invokes one or more dances. 
DancesTestCase
Each test case is defined by an instance of DancesTestCase:
pub struct DancesTestCase {
    pub name: String,
    pub description: String,
    pub steps: VecDeque<DanceTestStep>,
}

Notice that the test case defines a sequential set of steps. DancesTestCase offers a set of add_xxx_step methods that allow test steps to be added to the test case, where xxx specifies a particular a specific test step. For example, the following method adds a stage_holon_step to test case.
pub fn add_stage_holon_step(&mut self, holon: Holon) -> Result<(), HolonError> {
        self.steps.push_back(DanceTestStep::StageHolon(holon));
        Ok(())
    }

Tryorama Tests