//Ejb implemented

package com.infinite.jsf.provider.controller;

import java.sql.SQLException;
import java.sql.Time;
import java.text.SimpleDateFormat;
import java.util.ArrayList;
import java.util.Calendar;
import java.util.Collections;
import java.util.Comparator;
import java.util.Date;
import java.util.HashMap;
import java.util.List;
import java.util.Map;
import java.util.stream.Collectors;

import javax.faces.application.FacesMessage;
import javax.faces.context.FacesContext;
import javax.naming.NamingException;

import com.infinite.ejb.provider.bean.DoctorAvailabilityEjbImpl;
import com.infinite.ejb.provider.model.AvailableStatus;
import com.infinite.jsf.provider.dao.DoctorAvailabilityDao;
import com.infinite.jsf.provider.model.DoctorAvailability;
import com.infinite.jsf.provider.model.Doctors;
import com.infinite.jsf.provider.model.SlotType;
import com.infinite.jsf.util.DoctorAvailabilityConverter;

public class DoctorAvailabilityController {

    private DoctorAvailability availability;
    private DoctorAvailabilityDao availabilityDao;
    private String doctorId;
    private String message;
    private Date selectedDate;
    private List<DoctorAvailability> availabilityByDateList;
    private DoctorAvailability selectedAvailability;
    private DoctorAvailability backupAvailability;
    
    private com.infinite.ejb.provider.model.DoctorAvailability availabilityEjb;
    private DoctorAvailabilityEjbImpl availabilityEjbImpl;
    
    private List<String> selectedWeekdays; // Stores selected days (MON, TUE, etc.)
    private boolean removeSpecificSlots;
    private List<Date> futureAvailableDates;
    private Map<Date, Boolean> selectedDates = new HashMap<>();

    
    
    private static final Map<String, Integer> WEEKDAY_TO_CALENDAR;
    static {
        Map<String, Integer> map = new HashMap<>();
        map.put("MON", Calendar.MONDAY);
        map.put("TUE", Calendar.TUESDAY);
        map.put("WED", Calendar.WEDNESDAY);
        map.put("THU", Calendar.THURSDAY);
        map.put("FRI", Calendar.FRIDAY);
        map.put("SAT", Calendar.SATURDAY);
        map.put("SUN", Calendar.SUNDAY);
        WEEKDAY_TO_CALENDAR = Collections.unmodifiableMap(map);
    }
    
    
    public DoctorAvailabilityController() {
        this.availabilityEjb = new com.infinite.ejb.provider.model.DoctorAvailability();
        this.availabilityEjbImpl = new DoctorAvailabilityEjbImpl();
        this.availability = new DoctorAvailability();
        this.availability.setDoctor(new Doctors());
    }

    private String sortColumn = "";
    private boolean sortAscending = true;

    private int currentPage = 1;
    private int pageSize = 5;

    private int totalRecords;

    private boolean successFlag = false;
    
    private boolean updateSuccessFlag = false;
    
    private boolean activateSuccessFlag = false;
    
    private boolean deactivateSuccessFlag = false;

    public int getTotalRecords() {
        return (availabilityByDateList != null) ? availabilityByDateList.size() : 0;
    }

    public void setTotalRecords(int totalRecords) {
		this.totalRecords = totalRecords;
	}

	public int getCurrentPage() {
        return currentPage;
    }

    public void setCurrentPage(int currentPage) {
        this.currentPage = currentPage;
    }

    public int getPageSize() {
        return pageSize;
    }

    public void setPageSize(int pageSize) {
        this.pageSize = pageSize;
    }

    public int getTotalPages() {
        if (availabilityByDateList == null || availabilityByDateList.isEmpty()) return 1;
        return (int) Math.ceil((double) availabilityByDateList.size() / pageSize);
    }

    public boolean isNextButtonDisabled() {
        return currentPage >= getTotalPages();
    }

    public boolean isPreviousButtonDisabled() {
        return currentPage <= 1;
    }

    public List<DoctorAvailability> getPaginatedList() {
        if (availabilityByDateList == null) return null;

        int start = (currentPage - 1) * pageSize;
        int end = Math.min(start + pageSize, availabilityByDateList.size());

        if (start >= end) {
            currentPage = 1;
            start = 0;
            end = Math.min(pageSize, availabilityByDateList.size());
        }

        return availabilityByDateList.subList(start, end);
    }


    public void goToFirstPage() {
        currentPage = 1;
    }
 
    public void goToLastPage() {
        currentPage = getTotalPages();
    }
 

    public String nextPage() {
        if (currentPage < getTotalPages()) {
            currentPage++;
        }
        return null;
    }

    public String previousPage() {
        if (currentPage > 1) {
            currentPage--;
        }
        return null;
    }

    public void resetPagination() {
        currentPage = 1;
    }

    public void sortByAsc(String column) {
        this.sortColumn = column;
        this.sortAscending = true;
        sortAvailability();
        resetMessages();
    }

    public void sortByDesc(String column) {
        this.sortColumn = column;
        this.sortAscending = false;
        sortAvailability();
        resetMessages();
    }

    private void sortAvailability() {
        if (availabilityByDateList != null) {
            Collections.sort(availabilityByDateList, new Comparator<DoctorAvailability>() {
                public int compare(DoctorAvailability a1, DoctorAvailability a2) {
                    int result = 0;
                    switch (sortColumn) {
                        case "availabilityId":
                            result = safeCompare(a1.getAvailabilityId(), a2.getAvailabilityId());
                            break;
                        case "availableDate":
                            result = safeCompare(a1.getAvailableDate(), a2.getAvailableDate());
                            break;
                        case "startTime":
                            result = safeCompare(a1.getStartTime(), a2.getStartTime());
                            break;
                        case "endTime":
                            result = safeCompare(a1.getEndTime(), a2.getEndTime());
                            break;
                        case "slotType":
                            String slotType1 = a1.getSlotType() != null ? a1.getSlotType().toString() : "";
                            String slotType2 = a2.getSlotType() != null ? a2.getSlotType().toString() : "";
                            result = slotType1.compareToIgnoreCase(slotType2);
                            break;
                        case "recurring":
                            result = Boolean.compare(a1.isRecurring(), a2.isRecurring());
                            break;
                        case "totalSlots":
                            result = Integer.compare(a1.getTotalSlots(), a2.getTotalSlots());
                            break;
                        case "notes":
                            result = safeCompare(a1.getNotes(), a2.getNotes());
                            break;
                        case "doctorName":
                            String name1 = (a1.getDoctor() != null && a1.getDoctor().getDoctorName() != null)
                                           ? a1.getDoctor().getDoctorName() : "";
                            String name2 = (a2.getDoctor() != null && a2.getDoctor().getDoctorName() != null)
                                           ? a2.getDoctor().getDoctorName() : "";
                            result = name1.compareToIgnoreCase(name2);
                            break;
                        case "specialization":
                            String spec1 = (a1.getDoctor() != null && a1.getDoctor().getSpecialization() != null)
                                           ? a1.getDoctor().getSpecialization() : "";
                            String spec2 = (a2.getDoctor() != null && a2.getDoctor().getSpecialization() != null)
                                           ? a2.getDoctor().getSpecialization() : "";
                            result = spec1.compareToIgnoreCase(spec2);
                            break;
                        default:
                            result = 0;
                    }
                    return sortAscending ? result : -result;
                }

                private <T extends Comparable<T>> int safeCompare(T o1, T o2) {
                    if (o1 == null && o2 == null) return 0;
                    if (o1 == null) return -1;
                    if (o2 == null) return 1;
                    return o1.compareTo(o2);
                }
            });
        }
        currentPage = 1;
    }
    
    //Add Availability
    public String addAvailability() throws ClassNotFoundException, SQLException, NamingException {
        FacesContext context = FacesContext.getCurrentInstance();
        boolean isValid = true;
        List<String> duplicateDates = new ArrayList<>();
        this.successFlag = false;
        this.updateSuccessFlag = false;
        this.activateSuccessFlag = false;
        this.deactivateSuccessFlag = false;

        // Enable flash scope to keep messages after redirect
        context.getExternalContext().getFlash().setKeepMessages(true);

        // Normalize and validate doctor ID
        if (doctorId != null) {
            doctorId = doctorId.trim().toUpperCase();
        }
        
        if (doctorId == null || doctorId.trim().isEmpty()) {
            context.addMessage("availabilityForm:doctorId", new FacesMessage(FacesMessage.SEVERITY_ERROR, "Doctor ID is required.", null));
            isValid = false;
        } else if (!doctorId.matches("DOC\\d{3}")) {
            context.addMessage("availabilityForm:doctorId", new FacesMessage(FacesMessage.SEVERITY_ERROR, "Invalid Doctor ID format (e.g., DOC001).", null));
            isValid = false;
        }

        // Check doctor existence
        com.infinite.ejb.provider.model.Doctors doctor = availabilityEjbImpl.getDoctorById(doctorId);
        if (doctor == null || doctor.getProviderId() == null) {
            context.addMessage("availabilityForm:doctorId", new FacesMessage(FacesMessage.SEVERITY_ERROR, "Doctor ID is invalid or not linked to any provider.", null));
            isValid = false;
        }

        // Time validation
        Date startTimeDate = availability.getStartTime();
        Time startTime = null;
        if (startTimeDate == null) {
            context.addMessage("availabilityForm:startTime", 
                new FacesMessage(FacesMessage.SEVERITY_ERROR, "Enter Start Time (HH:mm)", null));
            isValid = false;
        } else {
            startTime = new Time(startTimeDate.getTime());
            // Add 6 AM validation
            if (!isStartTimeAfter6AM(startTimeDate)) {
                context.addMessage("availabilityForm:startTime",
                    new FacesMessage(FacesMessage.SEVERITY_ERROR,
                    "Start time must be after 6:00 AM", null));
                isValid = false;
            }
        }

        Date endTimeDate = availability.getEndTime();
        Time endTime = null;
        if (endTimeDate == null) {
            context.addMessage("availabilityForm:endTime", 
                new FacesMessage(FacesMessage.SEVERITY_ERROR, "End Time is required (HH:mm)", null));
            isValid = false;
        } else {
            endTime = new Time(endTimeDate.getTime());
            // Add 10 PM validation
            if (!isEndTimeBefore10PM(endTimeDate)) {
                context.addMessage("availabilityForm:endTime",
                    new FacesMessage(FacesMessage.SEVERITY_ERROR,
                    "End time must be before 10:00 PM", null));
                isValid = false;
            }
        }


        // Date validation for non-recurring
        Date selectedDate = null;
        if (!availability.isRecurring()) {
            selectedDate = availability.getAvailableDate();
            if (selectedDate == null) {
                context.addMessage("availabilityForm:date", new FacesMessage(FacesMessage.SEVERITY_ERROR, "Enter the Available Date (mm-dd-yyyy)", null));
                isValid = false;
            } else {
                Date todayNoTime = removeTime(new Date());
                Date selectedNoTime = removeTime(selectedDate);

                if (selectedNoTime.before(todayNoTime)) {
                    context.addMessage("availabilityForm:date", new FacesMessage(FacesMessage.SEVERITY_ERROR, "Date should not be in the past", null));
                    isValid = false;
                }

                Calendar cal = Calendar.getInstance();
                cal.setTime(todayNoTime);
                cal.add(Calendar.DAY_OF_MONTH, 30);
                Date maxAllowedDate = cal.getTime();

                if (selectedNoTime.after(maxAllowedDate)) {
                    String maxDateStr = new SimpleDateFormat("yyyy-MM-dd").format(maxAllowedDate);
                    context.addMessage("availabilityForm:date", new FacesMessage(FacesMessage.SEVERITY_ERROR, "Date should not exceed " + maxDateStr, null));
                    isValid = false;
                }
            }

            if (isValid && selectedDate != null && startTime != null && endTime != null) {
                if (availabilityEjbImpl.isAvailabilityExists(doctorId, selectedDate, startTime, endTime)) {
                    context.addMessage("availabilityForm:date", new FacesMessage(FacesMessage.SEVERITY_ERROR, 
                        "Doctor availability already exists for this date and time range.", null));
                    isValid = false;
                }
            }
        }

        // Validate recurring weekdays
        if (availability.isRecurring() && (selectedWeekdays == null || selectedWeekdays.isEmpty())) {
            context.addMessage("availabilityForm:weekdays", new FacesMessage(FacesMessage.SEVERITY_ERROR, "Please select at least one weekday.", null));
            isValid = false;
        }

        // Time range validation
        if (startTimeDate != null && endTimeDate != null) {
            if (endTimeDate.before(startTimeDate)) {
                context.addMessage("availabilityForm:endTime", new FacesMessage(FacesMessage.SEVERITY_ERROR, "End time should be after Start time.", null));
                isValid = false;
            }

            long durationMinutes = (endTimeDate.getTime() - startTimeDate.getTime()) / (60 * 1000);
            if (durationMinutes > 1440) {
                context.addMessage("availabilityForm:endTime", new FacesMessage(FacesMessage.SEVERITY_ERROR, "The availability range must not exceed 24 hours.", null));
                isValid = false;
            }

            int totalSlots = availability.getTotalSlots() != 0 ? availability.getTotalSlots() : 1;
            if (totalSlots > durationMinutes / 10) {
                context.addMessage("availabilityForm:totalSlots", new FacesMessage(FacesMessage.SEVERITY_ERROR,
                        "Total slots should not exceed " + (durationMinutes / 10) + " for a " + (durationMinutes / 60) + " hour duration.", null));
                isValid = false;
            }
        }

        // Slot type validation
        if (availability.getSlotType() == null || availability.getSlotType().toString().trim().isEmpty()) {
            context.addMessage("availabilityForm:slotType", new FacesMessage(FacesMessage.SEVERITY_ERROR, "Slot Type is required.", null));
            isValid = false;
        }

        // Total slots validation
        if (availability.getTotalSlots() <= 0) {
            context.addMessage("availabilityForm:totalSlots", new FacesMessage(FacesMessage.SEVERITY_ERROR, "Total slots must not be 0.", null));
            isValid = false;
        } else if (availability.getTotalSlots() > 1000) {
            context.addMessage("availabilityForm:totalSlots", new FacesMessage(FacesMessage.SEVERITY_ERROR, "Total slots must not exceed 1000.", null));
            isValid = false;
        }

        if (!isValid) {
            this.message = "Validation Failed";
            return null;
        }

        // Create EJB availability object directly
        com.infinite.ejb.provider.model.DoctorAvailability ejbAvailability = new com.infinite.ejb.provider.model.DoctorAvailability();
        
        // Set common properties
        ejbAvailability.setAvailabilityId(availability.getAvailabilityId());
        ejbAvailability.setSlotType(com.infinite.ejb.provider.model.SlotType.valueOf(availability.getSlotType().name()));
        ejbAvailability.setRecurring(availability.isRecurring());
        ejbAvailability.setNotes(availability.getNotes());
        ejbAvailability.setTotalSlots(availability.getTotalSlots());
        ejbAvailability.setCreatedAt(new Date());
        ejbAvailability.setUpdatedAt(new Date());
        ejbAvailability.setAvlStatus(com.infinite.ejb.provider.model.AvailableStatus.ACTIVE);
        
        // Set doctor
        ejbAvailability.setDoctor(doctor); // Use the doctor object we already retrieved
        
        // Set time fields
        ejbAvailability.setStartTime(startTime);
        ejbAvailability.setEndTime(endTime);

        if (availability.isRecurring()) {
            List<Date> recurringDates = calculateRecurringDates();
            if (recurringDates.isEmpty()) {
                context.addMessage(null, new FacesMessage(FacesMessage.SEVERITY_ERROR, "No matching dates found in the next 30 days.", null));
                return null;
            }

            // Check for duplicates
            for (Date availableDate : recurringDates) {
                if (availabilityEjbImpl.isAvailabilityExists(doctorId, availableDate, startTime, endTime)) {
                    SimpleDateFormat sdf = new SimpleDateFormat("yyyy-MM-dd");
                    duplicateDates.add(sdf.format(availableDate));
                }
            }

            if (!duplicateDates.isEmpty()) {
                context.addMessage("availabilityForm:weekdays", 
                    new FacesMessage(FacesMessage.SEVERITY_ERROR, 
                    "Doctor availability already exists for these dates: " + 
                    String.join(", ", duplicateDates), null));
                return null;
            }

            // Add recurring availabilities
            for (Date availableDate : recurringDates) {
                // Create a new instance for each date to avoid reference issues
                com.infinite.ejb.provider.model.DoctorAvailability recurringAvailability = 
                    new com.infinite.ejb.provider.model.DoctorAvailability();
                
                // Copy all properties
                recurringAvailability.setAvailabilityId(ejbAvailability.getAvailabilityId() + "-" + 
                    new SimpleDateFormat("yyyyMMdd").format(availableDate));
                recurringAvailability.setDoctor(ejbAvailability.getDoctor());
                recurringAvailability.setAvailableDate(availableDate);
                recurringAvailability.setStartTime(ejbAvailability.getStartTime());
                recurringAvailability.setEndTime(ejbAvailability.getEndTime());
                recurringAvailability.setSlotType(ejbAvailability.getSlotType());
                recurringAvailability.setRecurring(ejbAvailability.isRecurring());
                recurringAvailability.setNotes(ejbAvailability.getNotes());
                recurringAvailability.setAvlStatus(ejbAvailability.getAvlStatus());
                recurringAvailability.setTotalSlots(ejbAvailability.getTotalSlots());
                recurringAvailability.setCreatedAt(ejbAvailability.getCreatedAt());
                recurringAvailability.setUpdatedAt(ejbAvailability.getUpdatedAt());
                
                availabilityEjbImpl.addAvailability(recurringAvailability);
            }

            // Set success message and flag
            String successMsg = "Recurring Availability Added Successfully for " + recurringDates.size() + " days.";
            context.addMessage(null, new FacesMessage(FacesMessage.SEVERITY_INFO, successMsg, null));
            context.getExternalContext().getFlash().put("successMessage", successMsg);
            this.successFlag = true;
            
            resetFormAfterSuccess(context);
            return "addAvailability?faces-redirect=true";
        } else {
            // Set the single date
            ejbAvailability.setAvailableDate(availability.getAvailableDate());
            
            // Add single availability
            availabilityEjbImpl.addAvailability(ejbAvailability);
            
            // Set success message and flag
            String successMsg = "Availability Added Successfully...";
            context.addMessage(null, new FacesMessage(FacesMessage.SEVERITY_INFO, successMsg, null));
            context.getExternalContext().getFlash().put("successMessage", successMsg);
            this.successFlag = true;
            
            resetFormAfterSuccess(context);
            return "addAvailability?faces-redirect=true";
        }
    }
    private List<Date> calculateRecurringDates() {
        List<Date> dates = new ArrayList<>();
        Calendar cal = Calendar.getInstance();
        Date today = removeTime(new Date());
        cal.setTime(today);
        
        // Calculate end date (30 days from today)
        Calendar endCal = Calendar.getInstance();
        endCal.setTime(today);
        endCal.add(Calendar.DAY_OF_MONTH, 30);
        
        while (cal.getTime().before(endCal.getTime())) {
            int currentDayOfWeek = cal.get(Calendar.DAY_OF_WEEK);
            
            // Using traditional for loop for selected weekdays
            for (int i = 0; i < selectedWeekdays.size(); i++) {
                String selectedDay = selectedWeekdays.get(i);
                if (currentDayOfWeek == WEEKDAY_TO_CALENDAR.get(selectedDay)) {
                    dates.add((Date) cal.getTime().clone());
                    break;
                }
            }
            cal.add(Calendar.DAY_OF_MONTH, 1);
        }
        
        return dates;
    }

    private boolean isStartTimeAfter6AM(Date startTime) {
        if (startTime == null) return false;
        
        Calendar cal = Calendar.getInstance();
        cal.setTime(startTime);
        int hour = cal.get(Calendar.HOUR_OF_DAY);
        int minute = cal.get(Calendar.MINUTE);
        
        // Check if time is after 6:00 AM
        return hour > 6 || (hour == 6 && minute > 0);
    }

    private boolean isEndTimeBefore10PM(Date endTime) {
        if (endTime == null) return false;
        
        Calendar cal = Calendar.getInstance();
        cal.setTime(endTime);
        int hour = cal.get(Calendar.HOUR_OF_DAY);
        int minute = cal.get(Calendar.MINUTE);
        
        // Check if time is before 10:00 PM (22:00)
        return hour < 22 || (hour == 22 && minute == 0);
    }
    
    private void resetFormAfterSuccess(FacesContext context) {
        availability = new com.infinite.jsf.provider.model.DoctorAvailability();
        availability.setDoctor(new com.infinite.jsf.provider.model.Doctors());
        availabilityByDateList = null;
        doctorId = null;
        selectedWeekdays = null;
        context.getExternalContext().getFlash().setKeepMessages(true);
    }

    private Date removeTime(Date date) {
    	Calendar cal = Calendar.getInstance();
        cal.setTime(date);
        cal.set(Calendar.HOUR_OF_DAY, 0);
        cal.set(Calendar.MINUTE, 0);
        cal.set(Calendar.SECOND, 0);
        cal.set(Calendar.MILLISECOND, 0);
        return cal.getTime();
    }
    
    private Date mergeDateAndTime(Date datePart, Date timePart) {
        Calendar dateCal = Calendar.getInstance();
        dateCal.setTime(datePart);

        Calendar timeCal = Calendar.getInstance();
        timeCal.setTime(timePart);

        dateCal.set(Calendar.HOUR_OF_DAY, timeCal.get(Calendar.HOUR_OF_DAY));
        dateCal.set(Calendar.MINUTE, timeCal.get(Calendar.MINUTE));
        dateCal.set(Calendar.SECOND, 0);
        dateCal.set(Calendar.MILLISECOND, 0);

        return dateCal.getTime();
    }

    //Fetch Availability by doctor id and date
    public String fetchAvailabilityByDateAndDoctor() throws ClassNotFoundException, SQLException, NamingException {
        FacesContext context = FacesContext.getCurrentInstance();
        
        this.updateSuccessFlag = false;
        this.activateSuccessFlag = false;
        this.deactivateSuccessFlag = false;
        
        // Log input parameters
        System.out.println("=== Starting fetchAvailabilityByDateAndDoctor ===");
        System.out.println("Input - selectedDate: " + selectedDate);
        System.out.println("Input - doctorId: " + doctorId);

        // Input validation (unchanged)
        if (selectedDate == null) {
            System.out.println("Validation failed - selectedDate is null");
            context.addMessage("availabilityForm:date", 
                new FacesMessage(FacesMessage.SEVERITY_ERROR, "Please select a date.", null));
            availabilityByDateList = null;
            return null;
        }

        if (doctorId == null || doctorId.trim().isEmpty()) {
            System.out.println("Validation failed - doctorId is null or empty");
            context.addMessage("availabilityForm:doctorId", 
                new FacesMessage(FacesMessage.SEVERITY_ERROR, "Doctor ID is required.", null));
            availabilityByDateList = null;
            return null;
        }

        Date today = removeTime(new Date());
        Date inputDate = removeTime(selectedDate);
        if (inputDate.before(today)) {
            System.out.println("Validation failed - selected date is in past");
            context.addMessage("availabilityForm:date", 
                new FacesMessage(FacesMessage.SEVERITY_ERROR, "Date should not be in the past.", null));
            availabilityByDateList = null;
            return null;
        }

        doctorId = doctorId.trim().toUpperCase();
        if (!doctorId.matches("DOC\\d{3}")) {
            System.out.println("Validation failed - invalid doctorId format");
            context.addMessage("availabilityForm:doctorId", 
                new FacesMessage(FacesMessage.SEVERITY_ERROR, "Invalid Doctor ID format (e.g., DOC001).", null));
            availabilityByDateList = null;
            return null;
        }

//        try {
            // Get complete doctor info from EJB
            System.out.println("Calling EJB to get doctor by ID: " + doctorId);
            com.infinite.ejb.provider.model.Doctors ejbDoctor = availabilityEjbImpl.getDoctorById(doctorId);
            
            if (ejbDoctor == null) {
                System.out.println("Doctor not found for ID: " + doctorId);
                context.addMessage("availabilityForm:doctorId", 
                    new FacesMessage(FacesMessage.SEVERITY_ERROR, "Doctor not found.", null));
                availabilityByDateList = null;
                return null;
            }
            System.out.println("Found doctor: " + ejbDoctor.getDoctorId() + " - " + ejbDoctor.getDoctorName());

            // Get and convert availability data
            System.out.println("Calling EJB to get availability for doctor " + doctorId + " on date " + selectedDate);
            List<com.infinite.ejb.provider.model.DoctorAvailability> ejbAvailabilities = 
                availabilityEjbImpl.getAvailabilityByDateAndDoctor(selectedDate, doctorId);
            
            System.out.println("Received " + (ejbAvailabilities != null ? ejbAvailabilities.size() : "null") + " availability records");
            
            if (ejbAvailabilities == null || ejbAvailabilities.isEmpty()) {
                System.out.println("No availability records found");
                context.addMessage("availabilityForm:date", 
                    new FacesMessage(FacesMessage.SEVERITY_WARN, 
                    "No availability found for selected date and doctor.", null));
                availabilityByDateList = Collections.emptyList();
                return null;
            }

            // Convert each availability record
            availabilityByDateList = new ArrayList<>();
            for (com.infinite.ejb.provider.model.DoctorAvailability ejbAvailability : ejbAvailabilities) {
                System.out.println("Processing availability ID: " + ejbAvailability.getAvailabilityId());
                
                // Log details before conversion
                System.out.println("  - Doctor: " + (ejbAvailability.getDoctor() != null ? ejbAvailability.getDoctor().getDoctorId() : "null"));
                System.out.println("  - Doctor Name: " +(ejbAvailability.getDoctor().getDoctorName()));
                System.out.println("  - Specialization: " +(ejbAvailability.getDoctor().getSpecialization()));
                System.out.println("  - Date: " + ejbAvailability.getAvailableDate());
                System.out.println("  - Start: " + ejbAvailability.getStartTime());
                System.out.println("  - End: " + ejbAvailability.getEndTime());
                System.out.println("  - Status: " + ejbAvailability.getAvlStatus());
                
//                try {
                    com.infinite.jsf.provider.model.DoctorAvailability jsfAvailability = 
                        DoctorAvailabilityConverter.convertToJsf(ejbAvailability);
                    
                    // Set the complete doctor object
                    com.infinite.jsf.provider.model.Doctors jsfDoctor = new com.infinite.jsf.provider.model.Doctors();
                    jsfDoctor.setDoctorId(ejbDoctor.getDoctorId());
                    jsfDoctor.setDoctorName(ejbDoctor.getDoctorName());
                    jsfDoctor.setSpecialization(ejbDoctor.getSpecialization());
                    jsfAvailability.setDoctor(jsfDoctor);
                    
                    availabilityByDateList.add(jsfAvailability);
                    System.out.println("  - Successfully converted availability");
//                } catch (Exception e) {
//                    System.err.println("  - ERROR converting availability: " + e.getMessage());
//                    e.printStackTrace();
//                }
            }

            totalRecords = availabilityByDateList.size();
            System.out.println("Successfully processed " + totalRecords + " availability records");
            
            if (totalRecords == 0) {
                System.out.println("No valid availability records after conversion");
                context.addMessage("availabilityForm:date", 
                    new FacesMessage(FacesMessage.SEVERITY_WARN, 
                    "No availability found for selected date and doctor.", null));
                return null;
            }

            message = null;
            resetPagination();
            System.out.println("=== Finished fetchAvailabilityByDateAndDoctor successfully ===");
            return null;
    }
    // Update
    public String updateAvailability() throws ClassNotFoundException, SQLException, NamingException {
        FacesContext context = FacesContext.getCurrentInstance();
        context.getExternalContext().getFlash().setKeepMessages(true);

        this.updateSuccessFlag = false;
        this.activateSuccessFlag = false;
        this.deactivateSuccessFlag = false;
        
        if (selectedAvailability == null) {
            context.addMessage(null, 
                new FacesMessage(FacesMessage.SEVERITY_ERROR, "No availability selected for update.", null));
            return null;
        }

        // First check if there are any booked appointments for this availability
        boolean hasBookedAppointments = availabilityEjbImpl.hasBookedAppointments(selectedAvailability.getAvailabilityId());
        
        if (hasBookedAppointments) {
            context.addMessage(null,
                new FacesMessage(FacesMessage.SEVERITY_ERROR,
                "Cannot update availability. There are pending or booked appointments for this time slot.\n" +
                "Please deactivate the availability first if you need to make changes. Deactivate -> Update -> Activate", null));
            return null;
        }
        
        if (isWithin6Hours(selectedAvailability.getAvailableDate(), selectedAvailability.getStartTime())) {
            context.addMessage("availabilityForm:startTime",
                new FacesMessage(FacesMessage.SEVERITY_ERROR,
                "Cannot update availability. The start time is within 6 hours from now.", null));
            return null;
        }

        Date today = new Date();
        Date selectedDate = selectedAvailability.getAvailableDate();

        // Date Validation
        if (selectedDate == null) {
            context.addMessage("availabilityForm:date", 
                new FacesMessage(FacesMessage.SEVERITY_ERROR, "Enter the Available Date", null));
            return null;
        }
        if (removeTime(selectedDate).before(removeTime(today))) {
            context.addMessage("availabilityForm:date", 
                new FacesMessage(FacesMessage.SEVERITY_ERROR, "Date should not be in past", null));
            return null;
        }

        // Start Time
        Date startTime = selectedAvailability.getStartTime();
        if (startTime == null) {
            context.addMessage("availabilityForm:startTime", 
                new FacesMessage(FacesMessage.SEVERITY_ERROR, "Start Time is required.", null));
            return null;
        } else if (!isStartTimeAfter6AM(startTime)) {
            context.addMessage("availabilityForm:startTime",
                new FacesMessage(FacesMessage.SEVERITY_ERROR,
                "Start time must be after 6:00 AM", null));
            return null;
        }
        
        // If selected date is today, startTime should be in future
        if (removeTime(selectedDate).equals(removeTime(today))) {
            Date now = new Date();
            Date fullStartTime = mergeDateAndTime(selectedDate, startTime);
            if (fullStartTime.before(now)) {
                context.addMessage("availabilityForm:startTime", 
                    new FacesMessage(FacesMessage.SEVERITY_ERROR, "Start time should not be in the past.", null));
                return null;
            }
        }

        // End Time
        Date endTime = selectedAvailability.getEndTime();
        if (endTime == null) {
            context.addMessage("availabilityForm:endTime", 
                new FacesMessage(FacesMessage.SEVERITY_ERROR, "End Time is required.", null));
            return null;
        } else if (!isEndTimeBefore10PM(endTime)) {
            context.addMessage("availabilityForm:endTime",
                new FacesMessage(FacesMessage.SEVERITY_ERROR,
                "End time must be before 10:00 PM", null));
            return null;
        }
        Date fullStart = mergeDateAndTime(selectedDate, startTime);
        Date fullEnd = mergeDateAndTime(selectedDate, endTime);
        if (fullEnd.before(fullStart)) {
            context.addMessage("availabilityForm:endTime", 
                new FacesMessage(FacesMessage.SEVERITY_ERROR, "End time should be after Start time.", null));
            return null;
        }

        // Slot Type
        if (selectedAvailability.getSlotType() == null || 
            selectedAvailability.getSlotType().toString().trim().isEmpty()) {
            context.addMessage("availabilityForm:slotType", 
                new FacesMessage(FacesMessage.SEVERITY_ERROR, "Slot Type is required.", null));
            return null;
        }

        // Total Slots
        Integer totalSlots = selectedAvailability.getTotalSlots();
        if (totalSlots == null || totalSlots <= 0) {
            context.addMessage("availabilityForm:totalSlots",
                new FacesMessage(FacesMessage.SEVERITY_ERROR, "Enter Total Slots.", null));
            return null;
        }

        long durationMillis = fullEnd.getTime() - fullStart.getTime();
        long durationMinutes = durationMillis / (60 * 1000);
        int maxAllowedSlots = (int) (durationMinutes / 10);

        if (totalSlots > maxAllowedSlots) {
            context.addMessage("availabilityForm:totalSlots",
                new FacesMessage(FacesMessage.SEVERITY_ERROR,
                    "Total slots should not exceed " + maxAllowedSlots + " for a " + 
                    (durationMinutes / 60) + " hour duration.", null));
            return null;
        }

            // Convert JSF model to EJB model
            com.infinite.ejb.provider.model.DoctorAvailability ejbAvailability = 
                DoctorAvailabilityConverter.convertToEjb(selectedAvailability);
            
            // Set updated timestamp
            ejbAvailability.setUpdatedAt(new Date());

            // Call EJB
            availabilityEjbImpl.updateAvailability(ejbAvailability);

            // Set success flag and message
            this.updateSuccessFlag = true;
            context.addMessage(null, 
                new FacesMessage(FacesMessage.SEVERITY_INFO, "Availability updated successfully.", null));
            
            return "listAvailabilityByDate?faces-redirect=true";
    }
    
    private boolean isWithin6Hours(Date availabilityDate, Date startTime) {
        // Combine date and time
        Date fullStartTime = mergeDateAndTime(availabilityDate, startTime);
        
        // Current time
        Date now = new Date();
        
        // Calculate difference in milliseconds
        long diffMillis = fullStartTime.getTime() - now.getTime();
        
        // Convert to hours (6 hours = 6 * 60 * 60 * 1000 milliseconds)
        return diffMillis <= (6 * 60 * 60 * 1000);
    }
    
    // Activate Availability
    public String activateAvailability() throws ClassNotFoundException, SQLException, NamingException {
        FacesContext context = FacesContext.getCurrentInstance();
        context.getExternalContext().getFlash().setKeepMessages(true);
        
        // Reset all flags
        this.updateSuccessFlag = false;
        this.activateSuccessFlag = false;
        this.deactivateSuccessFlag = false;

        if (selectedAvailability == null || selectedAvailability.getAvailabilityId() == null) {
            context.addMessage(null, 
                new FacesMessage(FacesMessage.SEVERITY_ERROR, "No availability selected for activation.", null));
            return null;
        }

        if (isWithin6Hours(selectedAvailability.getAvailableDate(), selectedAvailability.getStartTime())) {
            context.addMessage(null,
                new FacesMessage(FacesMessage.SEVERITY_ERROR,
                "Cannot activate availability. The start time is within 48 hours from now.", null));
            return null;
        }
        
        // Convert JSF model to EJB model
        com.infinite.ejb.provider.model.DoctorAvailability ejbAvailability = 
            DoctorAvailabilityConverter.convertToEjb(selectedAvailability);
        
        // Verify current status
        if (ejbAvailability.getAvlStatus() == com.infinite.ejb.provider.model.AvailableStatus.ACTIVE) {
            context.addMessage(null,
                new FacesMessage(FacesMessage.SEVERITY_WARN,
                "Availability is already active.", null));
            return null;
        }

        // Call EJB service - change to return boolean for success/failure
        boolean success = availabilityEjbImpl.activateAvailability(ejbAvailability.getAvailabilityId());
        
        if (success) {
            // Get the updated availability
            com.infinite.ejb.provider.model.DoctorAvailability updatedAvailability = 
                availabilityEjbImpl.getAvailabilityById(ejbAvailability.getAvailabilityId());
            
            // Convert back to JSF model
            com.infinite.jsf.provider.model.DoctorAvailability updatedJsfAvailability = 
                DoctorAvailabilityConverter.convertToJsf(updatedAvailability);
            
            // Preserve doctor details if needed
            if (updatedJsfAvailability.getDoctor() == null || 
                updatedJsfAvailability.getDoctor().getDoctorName() == null) {
                updatedJsfAvailability.setDoctor(selectedAvailability.getDoctor());
            }
            
            this.selectedAvailability = updatedJsfAvailability;
            
            // Refresh the list
            refreshAvailabilityData();
            
            // Set success flag and message from controller
            this.activateSuccessFlag = true;
            context.addMessage(null, 
                new FacesMessage(FacesMessage.SEVERITY_INFO, 
                "Availability activated successfully! It is now available for new appointments.", null));
        } else {
            context.addMessage(null, 
                new FacesMessage(FacesMessage.SEVERITY_ERROR, 
                "Failed to activate availability.", null));
        }
        
        return "listAvailabilityByDate?faces-redirect=true";
    }

    public String deactivateAvailability() throws ClassNotFoundException, SQLException, NamingException {
        FacesContext context = FacesContext.getCurrentInstance();
        context.getExternalContext().getFlash().setKeepMessages(true);
        
        // Reset all flags
        this.updateSuccessFlag = false;
        this.activateSuccessFlag = false;
        this.deactivateSuccessFlag = false;

        if (selectedAvailability == null || selectedAvailability.getAvailabilityId() == null) {
            context.addMessage(null, 
                new FacesMessage(FacesMessage.SEVERITY_ERROR, "No availability selected for deactivation.", null));
            return null;
        }

        if (isWithin6Hours(selectedAvailability.getAvailableDate(), selectedAvailability.getStartTime())) {
            context.addMessage(null,
                new FacesMessage(FacesMessage.SEVERITY_ERROR,
                "Cannot deactivate availability. The start time is within 48 hours from now.", null));
            return null;
        }
        
        // Convert JSF model to EJB model
        com.infinite.ejb.provider.model.DoctorAvailability ejbAvailability = 
            DoctorAvailabilityConverter.convertToEjb(selectedAvailability);
        
        // Verify current status
        if (ejbAvailability.getAvlStatus() == com.infinite.ejb.provider.model.AvailableStatus.INACTIVE) {
            context.addMessage(null,
                new FacesMessage(FacesMessage.SEVERITY_WARN,
                "Availability is already inactive.", null));
            return null;
        }

        // Call EJB service - change to return boolean for success/failure
        boolean success = availabilityEjbImpl.deactivateAvailability(ejbAvailability.getAvailabilityId());
        
        if (success) {
            // Get the updated availability
            com.infinite.ejb.provider.model.DoctorAvailability updatedAvailability = 
                availabilityEjbImpl.getAvailabilityById(ejbAvailability.getAvailabilityId());
            
            // Convert back to JSF model
            com.infinite.jsf.provider.model.DoctorAvailability updatedJsfAvailability = 
                DoctorAvailabilityConverter.convertToJsf(updatedAvailability);
            
            // Preserve doctor details if needed
            if (updatedJsfAvailability.getDoctor() == null || 
                updatedJsfAvailability.getDoctor().getDoctorName() == null) {
                updatedJsfAvailability.setDoctor(selectedAvailability.getDoctor());
            }
            
            this.selectedAvailability = updatedJsfAvailability;
            
            // Refresh the list
            refreshAvailabilityData();
            
            // Set success flag and message from controller
            this.deactivateSuccessFlag = true;
            context.addMessage(null, 
                new FacesMessage(FacesMessage.SEVERITY_INFO, 
                "Availability deactivated successfully! All pending and booked appointments for this slot have been cancelled.", null));
        } else {
            context.addMessage(null, 
                new FacesMessage(FacesMessage.SEVERITY_ERROR, 
                "Failed to deactivate availability.", null));
        }
        
        return "listAvailabilityByDate?faces-redirect=true";
    }
    
    // Helper method to refresh availability data
    private void refreshAvailabilityData() throws ClassNotFoundException, SQLException, NamingException {
        if (selectedDate != null && doctorId != null) {
            List<com.infinite.ejb.provider.model.DoctorAvailability> ejbAvailabilities = 
                availabilityEjbImpl.getAvailabilityByDateAndDoctor(selectedDate, doctorId);
            
            availabilityByDateList = new ArrayList<>();
            for (com.infinite.ejb.provider.model.DoctorAvailability ejbAvail : ejbAvailabilities) {
                com.infinite.jsf.provider.model.DoctorAvailability jsfAvail = 
                    DoctorAvailabilityConverter.convertToJsf(ejbAvail);
                
                // Ensure doctor details are set
                if (ejbAvail.getDoctor() != null) {
                    com.infinite.jsf.provider.model.Doctors jsfDoctor = new com.infinite.jsf.provider.model.Doctors();
                    jsfDoctor.setDoctorId(ejbAvail.getDoctor().getDoctorId());
                    jsfDoctor.setDoctorName(ejbAvail.getDoctor().getDoctorName());
                    jsfDoctor.setSpecialization(ejbAvail.getDoctor().getSpecialization());
                    jsfAvail.setDoctor(jsfDoctor);
                }
                
                // If this is the selected availability, preserve its status
                if (selectedAvailability != null && 
                    selectedAvailability.getAvailabilityId() != null &&
                    selectedAvailability.getAvailabilityId().equals(jsfAvail.getAvailabilityId())) {
                    jsfAvail.setAvlStatus(selectedAvailability.getAvlStatus());
                }
                
                availabilityByDateList.add(jsfAvail);
            }
        }
    }
    
    public String resetMessages() {
    	this.updateSuccessFlag = false;
        this.activateSuccessFlag = false;
        this.deactivateSuccessFlag = false;
    	return null;
    }
    // Reset Full Form
    public String resetForm() {
    	this.availabilityEjb = new com.infinite.ejb.provider.model.DoctorAvailability();
    	this.availabilityEjb.setDoctor(new com.infinite.ejb.provider.model.Doctors());
//        this.availability = new DoctorAvailability();
//        this.availability.setDoctor(new Doctors());
        this.doctorId = null;
        this.selectedDate = null;
        this.message = null;
        this.availabilityByDateList = null;
        this.selectedAvailability = null;
        this.backupAvailability = null;
        this.successFlag = false; // Add this line

        return "addAvailability?faces-redirect=true";
    }
    
    // Reset Full Form
    public String resetAddFormBackButton() {
        this.availability = new DoctorAvailability();
        this.availability.setDoctor(new Doctors());
        this.doctorId = null;
        this.selectedDate = null;
        this.message = null;
        this.availabilityByDateList = null;
        this.selectedAvailability = null;
        this.backupAvailability = null;
        this.successFlag = false; // Add this line

        return "/menu?faces-redirect=true";
    }
    
    public String backToListAvailabilityButton() {
    	
    	this.successFlag = false;
        this.updateSuccessFlag = false;
        this.deactivateSuccessFlag = false;
        this.activateSuccessFlag = false;
        
        return "listAvailabilityByDate?faces-redirect=true";
    }
    
    public String resetSearchForm() {
        this.selectedDate = null;
        this.doctorId = null;
        this.availabilityByDateList = null;
        this.message = null;
        this.successFlag = false;
        

        return null;
    }

    public String backButton() {
    	
        this.selectedDate = null;
        this.availability = new DoctorAvailability();
        this.availability.setDoctor(new Doctors());
        this.doctorId = null;
        this.availabilityByDateList = null;
        this.message = null;
        this.currentPage = 0;
        this.successFlag = false;
        this.updateSuccessFlag = false;
        this.deactivateSuccessFlag = false;
        this.activateSuccessFlag = false;

    	return "/menu?faces-redirect=true";
    }

    // Reset Update
    public String resetUpdateForm() {
        if (backupAvailability != null && selectedAvailability != null) {
            selectedAvailability.setAvailableDate(backupAvailability.getAvailableDate());
            selectedAvailability.setStartTime(backupAvailability.getStartTime());
            selectedAvailability.setEndTime(backupAvailability.getEndTime());
            selectedAvailability.setSlotType(backupAvailability.getSlotType());
            selectedAvailability.setRecurring(backupAvailability.isRecurring());
            selectedAvailability.setTotalSlots(backupAvailability.getTotalSlots());
            selectedAvailability.setNotes(backupAvailability.getNotes());
            selectedAvailability.setDoctor(backupAvailability.getDoctor());
        }
        message = null;
        return null;
    }

    public void setSelectedAvailability(DoctorAvailability selectedAvailability) {
        this.selectedAvailability = selectedAvailability;

        if (selectedAvailability != null) {
            this.backupAvailability = new DoctorAvailability();
            backupAvailability.setAvailabilityId(selectedAvailability.getAvailabilityId());
            backupAvailability.setAvailableDate(selectedAvailability.getAvailableDate());
            backupAvailability.setStartTime(selectedAvailability.getStartTime());
            backupAvailability.setEndTime(selectedAvailability.getEndTime());
            backupAvailability.setSlotType(selectedAvailability.getSlotType());
            backupAvailability.setRecurring(selectedAvailability.isRecurring());
            backupAvailability.setTotalSlots(selectedAvailability.getTotalSlots());
            backupAvailability.setNotes(selectedAvailability.getNotes());
            backupAvailability.setDoctor(selectedAvailability.getDoctor());
        }
    }

    // Getters and Setters

    
    
    public DoctorAvailability getAvailability() throws ClassNotFoundException, SQLException, NamingException {
        if (availability.getAvailabilityId() == null) {
                String newId = availabilityEjbImpl.generateAvailabilityId();
                availability.setAvailabilityId(newId);
        }
        return availability;
    }

	public DoctorAvailability getBackupAvailability() {
		return backupAvailability;
	}

	public void setBackupAvailability(DoctorAvailability backupAvailability) {
		this.backupAvailability = backupAvailability;
	}

	public String getSortColumn() {
		return sortColumn;
	}

	public void setSortColumn(String sortColumn) {
		this.sortColumn = sortColumn;
	}

	public boolean isSortAscending() {
		return sortAscending;
	}

	public void setSortAscending(boolean sortAscending) {
		this.sortAscending = sortAscending;
	}

	public void setAvailability(DoctorAvailability availability) {
        this.availability = availability;
    }

    public DoctorAvailabilityDao getAvailabilityDao() {
        return availabilityDao;
    }

    public void setAvailabilityDao(DoctorAvailabilityDao availabilityDao) {
        this.availabilityDao = availabilityDao;
    }

    public String getDoctorId() {
        return doctorId;
    }

    public void setDoctorId(String doctorId) {
        this.doctorId = doctorId;
    }

    public Date getSelectedDate() {
        return selectedDate;
    }

    public void setSelectedDate(Date selectedDate) {
        this.selectedDate = selectedDate;
    }

    public List<DoctorAvailability> getAvailabilityByDateList() {
        return availabilityByDateList;
    }

    public void setAvailabilityByDateList(List<DoctorAvailability> availabilityByDateList) {
        this.availabilityByDateList = availabilityByDateList;
    }

    public DoctorAvailability getSelectedAvailability() {
        return selectedAvailability;
    }

    public String getMessage() {
        return message;
    }

    public void setMessage(String message) {
        this.message = message;
    }

	public com.infinite.ejb.provider.model.DoctorAvailability getAvailabilityEjb() {
		return availabilityEjb;
	}

	public void setAvailabilityEjb(com.infinite.ejb.provider.model.DoctorAvailability availabilityEjb) {
		this.availabilityEjb = availabilityEjb;
	}

	public DoctorAvailabilityEjbImpl getAvailabilityEjbImpl() {
		return availabilityEjbImpl;
	}

	public void setAvailabilityEjbImpl(DoctorAvailabilityEjbImpl availabilityEjbImpl) {
		this.availabilityEjbImpl = availabilityEjbImpl;
	}
	
	public List<String> getSelectedWeekdays() {
        return selectedWeekdays;
    }

    public void setSelectedWeekdays(List<String> selectedWeekdays) {
        this.selectedWeekdays = selectedWeekdays;
    }
    
    public boolean isSuccessFlag() {
        return successFlag;
    }

    public void setSuccessFlag(boolean successFlag) {
        this.successFlag = successFlag;
    }

	public boolean isRemoveSpecificSlots() {
		return removeSpecificSlots;
	}

	public void setRemoveSpecificSlots(boolean removeSpecificSlots) {
		this.removeSpecificSlots = removeSpecificSlots;
	}

	public List<Date> getFutureAvailableDates() {
		return futureAvailableDates;
	}

	public void setFutureAvailableDates(List<Date> futureAvailableDates) {
		this.futureAvailableDates = futureAvailableDates;
	}

	public Map<Date, Boolean> getSelectedDates() {
		return selectedDates;
	}

	public void setSelectedDates(Map<Date, Boolean> selectedDates) {
		this.selectedDates = selectedDates;
	}
    
	public boolean isUpdateSuccessFlag() {
        return updateSuccessFlag;
    }

    public void setUpdateSuccessFlag(boolean updateSuccessFlag) {
        this.updateSuccessFlag = updateSuccessFlag;
    }

	public boolean isActivateSuccessFlag() {
		return activateSuccessFlag;
	}

	public void setActivateSuccessFlag(boolean activateSuccessFlag) {
		this.activateSuccessFlag = activateSuccessFlag;
	}

	public boolean isDeactivateSuccessFlag() {
		return deactivateSuccessFlag;
	}

	public void setDeactivateSuccessFlag(boolean deactivateSuccessFlag) {
		this.deactivateSuccessFlag = deactivateSuccessFlag;
	}
}