# Sample State

{
  entities: {
    teams: {
      1: {
        id: 1,
        name: 'Marketing',
        projectIds: [2,7,9],
        usersIds: [1,3,4,7,8,9],
        teamLeadId: 4,
        created_at: '03/14/2014',
        last_updated: '03/14/2018'
      },
      2: {
        id: 1,
        name: 'Development',
        projectIds: [2,6,57],
        usersIds: [1,4,7,12,68],
        teamLeadId: 1,
        created_at: '03/14/2014',
        last_updated: '03/14/2018'
      },
    projects: {
      1: {
        id: 1,
        name: 'Team Vacation',
        description: 'Let us all go on a trip together!',
        teamIds: [1,2],
        columnIds: [7,8,9,12],
        created_at: '03/14/2018',
        last_updated: '06/17/2018'
      },
      2: {
        id: 2,
        name: 'Team Stay-cation',
        description: 'We are staying home and sleeping',
        teamIds: [12,16],
        columnIds: [6,13,19],
        created_at: '03/14/2018',
        last_updated: '06/17/2018'
      }
    columns: {
      7: {
        id: 7,
        name: 'Plan',
        projectId: 1,
        taskIds: [50,78,84,92,106]
      },
      8: {
        id: 8,
        name: 'Pack!',
        projectId: 1,
        taskIds: [58,79,82,94,129]
      }
    tasks: {
      50: {
        id: 50,
        name: 'Decide where to go',
        description: 'We need to go somewhere fun! I think New Orleans is great! What do you think?',
        dueDate: '08/14/2018',
        assignee: 2,
        creator: 1,
        completed: true,
        completedBy: 2,
        attachment: 'google.com/mardi+gras',
        created_at: '03/14/2018',
        last_updated: '06/17/2018',
        columnId: 7,
        tagIds: [2,5,7]
      },
      94: {
        id: 94,
        name: 'Remember to take sunscreen!',
        description: 'Joey, can you be in charge of sunscreen?',
        dueDate: '08/14/2018',
        assignee: 5,
        creator: 2,
        completed: false,
        created_at: '03/14/2018',
        last_updated: '06/17/2018',
        columnId: 8,
        tagIds: [5,9,10]
      }
    tags: {
      2: {
        id: 2,
        name: 'Post-Summer Vacation',
        color: '#800000',
        taskIds: [50]
      },
      5: {
        id: 5,
        name: 'New Orleans',
        color: '#F8B5A6',
        taskIds: [50, 94]
      }
  }
}