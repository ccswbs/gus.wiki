This is where old code goes to ~die~ await possible resuscitation.

## Events widget

### Code from events.js

```
import React from 'react';
import PropTypes from 'prop-types';
import { StaticQuery, graphql } from 'gatsby';
import { contentExists } from 'utils/ug-utils.js';
import moment from 'moment';
import 'styles/events.css';

function findMatches(fromDrupal, fromWP) {
    for (let i=0; i < fromDrupal.length; i++) {
        for (let j=0; j < fromWP.length; j++) {
            return fromDrupal[i].name === fromWP[j].name;
        }
    }
}

const generateEvents = (data, eventData) => {
    let drupalCategories = eventData.relationships.field_event_category;
    let matchAllCategories = eventData.field_match_categories;
    let title = eventData.field_title;
    let allEvents = data.allWpEvent.edges;
    let shownEvents = [];
    let colClasses;
    
    if (matchAllCategories) {
        for (let i=0; i < allEvents.length; i++) {        
            if (JSON.stringify(drupalCategories) === JSON.stringify(allEvents[i].node.eventsCategories.nodes)) {
                shownEvents.push(allEvents[i]);
            }        
        } 
    } else {
        for (let i=0; i < allEvents.length; i++) {
            if (findMatches(drupalCategories, allEvents[i].node.eventsCategories.nodes)) {
                shownEvents.push(allEvents[i]);
            }
        } 
    }
    
    switch(shownEvents.length) {
        case 1:
            colClasses = " col";
        break;
        case 2:
            colClasses = " col-md-6";
        break;
        case 3:
            colClasses = " col-xl-4";
        break;
        default:
            colClasses = " col-xl-3 col-md-6";
        break;
    }    
    
    return (<React.Fragment key={eventData.drupal_id}>
        <h2 className="mb-5">{contentExists(title) ? title : "Upcoming Events"}</h2>
        {contentExists(shownEvents) ? 
        <div className="gy-0">
          <ul className="event-list row gx-3 gy-5 mb-5">
          {shownEvents.slice(0,4).map(wpEvent => {
              let eventMonth = moment(wpEvent.node.startDate,"YYYY-MM-DD").format("MMM");
              let eventDay = moment(wpEvent.node.startDate,"YYYY-MM-DD").format("D");
              let eventStartTime = moment(wpEvent.node.startDate,"YYYY-MM-DD HH:mm").format("h:mm A");
              let eventEndTime = moment(wpEvent.node.endDate,"YYYY-MM-DD HH:mm").format("h:mm A");
              let eventLink = (contentExists(wpEvent.node.url) ? wpEvent.node.url : "https://news.uoguelph.ca" + wpEvent.node.uri);
              
              let srMonth = moment(wpEvent.node.startDate,"YYYY-MM-DD").format("MMMM");
              let srDayName = moment(wpEvent.node.startDate,"YYYY-MM-DD").format("dddd");
              let srDayNumber = moment(wpEvent.node.startDate,"YYYY-MM-DD").format("Do");
              
              return (<>
              <li key={wpEvent.node.id} className={"card border-0 flex-row" + colClasses}>
                  <div className="event-day col-3 col-md-4 col-xl-4 border border-5 d-flex me-3 p-2" aria-hidden="true">
                      <p className="align-self-center mb-0 mx-auto text-center w-50">
                          <span className="fs-2 text-nowrap text-uppercase">{eventMonth}</span> <span className="display-4 fw-bold text-nowrap">{eventDay}</span>
                      </p>
                  </div>
                  <div className="card-body col d-flex flex-column pt-0 pb-0 ps-0">
                      <a className="event-title border-0 fs-4 fw-bold lh-base stretched-link text-decoration-none" href={eventLink}>{wpEvent.node.title}</a>
                      <p className="fs-4 mt-auto mb-0"><span className="visually-hidden">Happening on {srDayName} {srMonth} {srDayNumber} from </span><time datetime={wpEvent.node.startDate}>{eventStartTime}</time> to <time datetime={wpEvent.node.endDate}>{eventEndTime}</time></p>
                  </div>
              </li>
              </>)
          })}
          </ul>
        </div>
    
        : <p>No events at this time.</p>}
    </React.Fragment>)
}

const Events = ({eventData}) => (
  <StaticQuery
    query={
      graphql`query EventsQuery {
          allWpEvent(filter: {isPast: {eq: false}}, sort: {startDate: ASC}) {
            edges {
              node {
                id
                title
                startDate
                endDate
                uri
                url
                eventsCategories {
                  nodes {
                    name
                  }
                }
              }
            }
          }
        }

        fragment EventsParagraphFragment on paragraph__events_widget {
          drupal_id
          field_match_categories
          field_title
          relationships {
            field_event_category {
              name
            }
          }
        }`
      }
    render={data => generateEvents(data, eventData)}
  />
)

Events.propTypes = {
    eventData: PropTypes.object,
}
Events.defaultProps = {
    eventData: ``,
}

export default Events

```

### Code from gatsby-config.js
```
    {
      resolve: `gatsby-source-wordpress`,
      options: {
        catchLinks: false,
        url:
        // allows a fallback url if WPGRAPHQL_URL is not set in the env, this may be a local or remote WP instance.
          process.env.WPGRAPHQL_URL ||
          `https://live-ug-news.pantheonsite.io/graphql`,
        schema: {
          //Prefixes all WP Types with "Wp" so "Post and allPost" become "WpPost and allWpPost".
          typePrefix: `Wp`,
          perPage: 20,
          requestConcurrency: 2,
          previewRequestConcurrency: 2,
          timeout: 60000,
        },
        develop: {
          //caches media files outside of Gatsby's default cache an thus allows them to persist through a cache reset.
          hardCacheMediaFiles: true,
        },
        type: {
          Event: {
            limit:
              process.env.NODE_ENV === `development`
                ? // Lets just pull 25 posts in development to make it easy on ourselves (aka. faster).
                  5
                : // and we don't actually need more than 50 in production for this particular site
                  50,
          },
          Comment: {exclude: true},
          Menu: {exclude: true},
          MenuItem: {exclude: true},
          Taxonomy: {exclude: true},
          Category: {exclude: true},
          UserRole: {exclude: true},
          PostFormat: {exclude: true},
          Page: {exclude: true},
          Post: {exclude: true},
          Tag: {exclude: true},
          User: {exclude: true},
        },
      },
    },
```

### Code from gatsby-node.js

```
    type WpEventToEventsCategoryConnection implements Node {
      nodes: [WpEventsCategory]
    }
    type WpEventsCategory implements Node {
      name: String
    }
    `,

    schema.buildObjectType({
      name: `WpEvent`,
      interfaces: [`Node`],
      fields: {
        endDate: `String`,
        startDate: `String`,
        title: `String`,
        url: `String`,
        eventsCategories: `WpEventToEventsCategoryConnection`,
        isPast: {
          type: `Boolean`,
          resolve: (source) => new Date(source.startDate) < new Date(),
        },
      },
    }),
```

### Code from widgets.js

`import Events from 'components/shared/events';`

From the widgetSelector switch statement:
```
    case "paragraph__events_widget":
        return <Events eventData={widget} />;
```

From the graphql query:

```
    ... on paragraph__events_widget {
      ...EventsParagraphFragment
    }
```

## Related Pages widget

### Code from relatedPages.js

```
import PropTypes from 'prop-types';
import React from 'react';
import Grid from 'components/shared/grid';
import GridCell from 'components/shared/gridCell';
import { Link } from 'gatsby';
import { contentExists } from 'utils/ug-utils';

function RelatedPages (props) {
    if(contentExists(props.pageData) && props.pageData.length !== 0){
        if(props.displayType === 'grid') {

            return (
                <React.Fragment>
                    {props.pageData.map (paragraph  => {
                        if(contentExists(paragraph.relationships.field_list_pages)){
                            let relatedPages = paragraph.relationships.field_list_pages;
                            return(
                                <Grid key={paragraph.drupal_id}>
                                    {relatedPages.map(page => {
                                    const image = (contentExists(page.relationships.field_hero_image)) ? page.relationships.field_hero_image.relationships.field_media_image : null;
                                    const imageFile = (contentExists(image)) ? <img src={image.localFile.childImageSharp.resize.src} alt="" /> : null;

                                    return <GridCell key={page.drupal_id} 
                                                url={page.fields.alias.value} 
                                                image={imageFile}
                                                heading={page.title}
                                                headingLevel="h3" />
                                    })}
                                </Grid>
                            )
                        }
                        return null;
                    })}
                </React.Fragment>
            )
        }else {

            return (
                <React.Fragment>
                    {props.pageData.map (paragraph  => {
                        if(contentExists(paragraph.relationships.field_list_pages)){
                            let relatedPages = paragraph.relationships.field_list_pages;
                            return(
                                <ul key={paragraph.drupal_id}>
                                    {relatedPages.map(page => {
                                    return <li key={page.drupal_id} >
                                            <Link to={page.fields.alias.value}>{page.title}</Link>
                                        </li>
                                    })}
                                </ul>
                            )
                        }
                        return null;
                    })}
                </React.Fragment>
            )
        }
    }

    return null;

}

RelatedPages.propTypes = {
    pageData: PropTypes.array,
    displayType: PropTypes.string,
}
  
RelatedPages.defaultProps = {
    pageData: ``,
    displayType: `list`,
  }

export default RelatedPages
```