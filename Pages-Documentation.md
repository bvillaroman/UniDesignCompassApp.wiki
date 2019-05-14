# Documentation for /pages/...
:toc:

## About
- Kelly

About is a static page displaying the Universal Design Compass mission, team, and contact.

## Analytics
- Ramon

## Compass
- Jeter and Abraham

## Dashboard
- Abraham

## Create
- Abraham
[ReadMe to the Create Page](docs/Pages/Create/Create.MD)

## Process
- Abraham

## HomePage
- Kelly

The homepage is exactly what it is, a home page. 

## Login

## SignUp

## Profile
- Kelly

The profile displays the user's projects and user settings. They are able to access all of their compasses via this page and edit their name, phone number and email. 

Tabs from react-bootstrap is utilized to tab through the projects and user settings. 
```html
import { Tab, Tabs } from 'react-bootstrap';

class Profile extends Component {
...
  render() {
    ...
    return (
      ...
      <Tabs defaultActiveKey="projects" transitions={false} style={{width:100 + "%"}}>
        <Tab eventKey="projects" title="Projects">
          <h2 className="text-center">Processes</h2>
          {/*...*/}
        </Tab>
        <Tab eventKey="settings" title="Settings">
          <h2 className="text-center">General Account Settings</h2>
          {/*...*/}
        </Tab>
      </Tabs>
    );
  }
}

export default connect(mapStateToProps, mapDispatchToProps)(Profile);
```