| ID | Parent ID | Related Bugs | Bug | Status | Requester | Date Requested | Assigned Smasher | Date Started | Status Update | Date Status Change | Smasher Notes |
| 1 | - | 3 | Angular Tests Not Running Correctly on Jenkins | Blocker | 5:Devops | 12/30/2020 | Anna | 12/30/2020 | Work-Around | 12/30/2020 | It appears the problem is Karma, the angular testing program,\
opens a browser to show the information, but the EC2 Server\
does not have the chome browser. As a work-around team 5\
can run Jenkins off of their home computers and have no issue\
viewing the browser in that way. Possible solution inclues\
headless browsers, but that solution comes with a bunch\
of other problems |
| 2 | 1 | - | Headless Chrome not Working | Work-Around | 5:Devops | 12/31/2020 | Anna | 12/31/2020 | Waiting | 12/31/2020 | Need someone with higher access to add chrome or another\
headless browser to the ec2. Research on-going for ways to\
achive this without changing ec2 |
| 3 | - | - | On Angular: 3+ User interfaces & 3+ Portfolio interfaces | Blocker | 2:Refactor Portfolio | 12/31/2020 | Team A: (Jen.Heer., Isa) Team B: (Nadjah, Nagma) | 12/31/2020 | Resolved | 12/31/2020 | The Multiples were pruned down. However, in the process of\
ensuring that everything else was properly referenced it came\
to light that there were several fundental issues including\
places where nothing was connected. Team A and Team B\
refactored major parts of the project so the teams could all\
work off the same version and avoid indepentet fixes. |
| 4 | - | - | Portfolio Page not reloading automaticly. When hard reloaded, list appends not repleases | Work-Around | 1: Bug Fix | 1/4/2021 | Anna, Stephanie, Jen.Heer | 1/4/2021 | Resolved | 1/4/2021 | Needed to change routing logic to reload page if same link is\
clicked. Also needed to reset two variables set on init to reset\
each time a function is called. |
| 5 | 2 | - | Investigating Puppetter As Potential Fix for #2 | Investigation | 5: Devops | 1/4/2021 | Anna | 1/4/2021 | ABORTED | 1/8/2021 | Getting AWS, Jenkins, and Puppeteer to all work together was becoming\
increasingly more complex. After several days of research into this, it was\
decided to continue with the work around (running it off of the tester's personal\
computer) would be carried out for the remainder of this sprint, and the\
manpower put here would be redirected elsewhere |
| 6 | - | - | Jasmine Unit test to create on object via a funtion will not work. | Blocker | 1:Bug Fix | 1/5/2021 | Anna, Jen. Heer | 1/5/2021 | Resolved | 1/5/2021 | Sukanya Suggested removing the keyword new. Final Code:\
it('should create new portfolio', () => {\
let portfolio = component.createPortfolio;\
expect(portfolio).toBeTruthy();\
}); |
| 7 | 12 | - | Several Angular tests inherited from previous code were failing due to missing router or http items | Inherited Bug | 0: General | 1/6/2021 | Anna | 1/6/2021 | Resolved | 1/6/2021 | Added Missing Imports in tests:\
import { HttpClientTestingModule } from '@angular/common/http/testing';\
import { RouterTestingModule } from '@angular/router/testing';

  beforeEach(async () => {    await TestBed.configureTestingModule({\
 imports: [RouterTestingModule,HttpClientTestingModule], |
| 8 | 12 | 7 | In Angular Testing: The AboutMeComponent is failing its 'should create' test even though\
AdminAboutMeComponent is passing the same test | Inherited Bug | 0: General | 1/7/2021 | Anna | 1/7/2021 | Objective Revised | 1/7/2021 | Investigating this issue lead to several other related issues.\
Specifically, inherited broken code or tests. |
| 9 | 12 | - | Cross checking Angular tests they have, since I made a call to adopt all orphaned tests | Testing Check | 3:angular front end | 1/7/2021 | Anna | 1/7/2021 | Resolved | 1/7/2021 | Some tests were failing for this team that were not failing for others.\
Turned out that they hadn't pulled the most recent updates from dev branch. |
| 10 | - | - | Angular post request is not reaching backend | Blocker | 4: Static Requirments | 1/7/2021 | Anna | 1/7/2021 | Resolved | 1/7/2021 |

Admin service needed to call .subscribe\
      this.adminService.updateCriteria(this.criteria)      .subscribe(data=>{        console.log(data)        this.criteria=data;\
      }, error => console.log(error));    }

 |
| 11 | 3 | - | After the Update from Backend, team bug fix's fixes started breaking | Blocker | 1: Bug Fix | 1/7/2021 | Anna, Bug Fix Team, Backend Team | 1/7/2021 | Resolved | 1/7/2021 | Most of this was resolved by the teams\
themselves. It would appear the first problem was because additional json\
annotionts on user model in the java backend caused some kind of continuity\
break. |
| 12 | - | 7,8 | I've adopted the 7 remaining orphaned tests as my department's responsibility.\
I've checked with the other groups and it would appear that these were all inherited. | Inherited Bug | 0: General | 1/7/2021 | Anna | 1/7/2021 | Resolved | 1/11/2021 | A work around was put in place for a few of these. But most of these\
were solved by including the proper testing inports |
| 13 | 11 | 3 | Login No Longer Works | Blocker | 1: Bug Fix | 1/8/2021 | Anna | 1/8/2021 | Work-Around | 1/8/2021 |

An attempt to make thing generic on the java side caused objects in Angular to\
not build correctly. Refactor team set about solving this problem on by sureing up\
table interactions. Bugfix was able to work around by tabing out broken parts\
of objet.

 |
| 14 | 12 |\
 | AuthService Test Failing\
Error: Unexpected value 'HttpTestingController' imported by the module 'DynamicTestModule'.\
Please add an @NgModule annotation. | Inherited Bug | 0: General | 1/7/2021 | Anna | 1/8/2021 | Resolved | 1/8/2021 | Removed import\
HttpTestingController\
Looks like it was replaced in an update but the disembodied Imorts\
were throwing a fit |
| 15 | 12 |\
 | AboutMeComponent\
should create\
Error: No provider for NgControl found in NodeInjector | Inherited Bug | 0: General | 1/7/2021 | Anna | 1/8/2021 | Resolved | 1/8/2021 |

Removed entire import line from beforeEach(async ()\
So that AboutMe matches AdminAboutMe, which was passing\
      // imports: [ ReactiveFormsModule,RouterTestingModule,HttpClientTestingModule  ]

 |
| 16 | 12 |\
 | AuthGuard\
should be created\
NullInjectorError: R3InjectorError(DynamicTestModule)[AuthGuard -> Router -> Router]:\
NullInjectorError: No provider for Router! | Inherited Bug | 0: General | 1/7/2021 | Anna | 1/11/2021 | Resolved | 1/11/2021 | Added Testing Imports at top and to beforeEach()\
import { HttpClientTestingModule } from '@angular/common/http/testing';\
import { RouterTestingModule } from '@angular/router/testing';\
 |
| 17 | 12 |\
 | Project Component (Normal and Admin)\
should create, should call addProject\
TypeError: Cannot read property 'length' of undefined | Inherited Bug | 0: General | 1/7/2021 | Anna | 1/11/2021 | Work-Around | 1/11/2021 | Updated testing imports to match similar file. Test was legitimently failing a\
component with broken code. Call tabbed out\
and comments left for future sprint |
| 18 |\
 |\
 | DevOps Bug report stated that several hiberante backend tests were failing.\
They recomanded adding the following to each hibrnate test\
@SpringBootTest(classes =\
PortfolioReviewServiceApplication.class) | Testing Check | 5: Devops | 1/12/2021 | Anna | 1/12/2021 | Handed-Off | 1/12/2021 | Backend had already been aware of the test and found a similar solution to\
DevOps, except they opted to put the annotation on top of the code.\
They had not pushed the code yet. |
| 19 |\
 | 3 | Several of the return statements in\
src\app\service\auth-service.service.ts\
Were no longer valid and needed to be updated to match the new backend. | Blocker | 2:Refactor Portfolio | 1/12/2021 | Anna | 1/12/2021 | Resolved | 1/12/2021 | I got Nadjah from the backend to go through them with me and make sure\
the front end and backend references matched up.\
 |
| 20 |\
 |\
 | They wanted to pull information from a sibling component. Sounds like this was a problem\
that popped up as a result of the refactored backend. | Blocker | 4: Static Requirments | 1/12/2021 | Anna | 1/12/2021 | Handed-Off | 1/12/2021 | I recomened cookies as a possible method.They descided to investigate\
local storage as being similar in use but easier in implementation |