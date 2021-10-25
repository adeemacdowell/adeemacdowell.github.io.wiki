# Checklist

## Back end

remove queryset ordering

using __id in filters

unused inits

unused functions

remove totals from filter_queryset()

`get_content_type
`

Class based views

`@method_decorator(decorators, name="dispatch")`

`class ReportTotals(generic_report_views.ReportTotals):`

Use .values() from the queryset, also .prefetch()

## Front end

dates in csv

`required_date: moment.tz(row.required_date, this.service.timezone).format('YYYY-MM-DD'),
`

`delete row.$$hashKey;
`

mixin - is it using the super functions

`clearFilter()
`
breadcrumbs

uib-popover="Run the [[$ctrl.service.title]] report"

add class="hidecelltext"

`import {ReportControllerClass} from '../../../reports/static/classes/report-controller.class';  
`

Use the alias ReportClasses/report-controller.class

`<td>[[ line.order_placed | datetz:"dd MMM yyyy" : timezone ]]</td>
`


